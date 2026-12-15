---
layout: post
title: Compose LaunchedEffect, DisposableEffect, SideEffect 차이 정리
description: "Compose에서 부수 효과(side effect)를 다루는 LaunchedEffect, DisposableEffect, SideEffect의 역할과 실행 시점, 사용 기준을 비교합니다."
modified: 2026-12-15
tags: [Compose, LaunchedEffect, DisposableEffect, SideEffect, Kotlin]
categories: [개발, Compose]
permalink: "/compose/compose-side-effects/"
---

Composable 함수는 상태를 UI로 바꾸는 순수한 함수에 가깝게 작성하는 것이 원칙입니다. 하지만 실제 화면에서는 네트워크 호출, 리스너 등록, 로그 전송처럼 UI 바깥에 영향을 주는 작업이 필요합니다. 이런 작업을 부수 효과(side effect)라고 하며, Compose는 이를 안전하게 실행하기 위한 API를 제공합니다.

이 글에서는 가장 자주 쓰이는 LaunchedEffect, DisposableEffect, SideEffect 세 가지의 실행 시점과 용도를 비교해 정리합니다.

## 왜 별도의 API가 필요한가

Composable 함수 본문은 Recomposition 때마다 다시 실행될 수 있고, 실행 순서나 횟수를 개발자가 직접 통제할 수 없습니다. 따라서 본문에 다음과 같은 코드를 그대로 두면 문제가 생깁니다.

```kotlin
@Composable
fun BadExample(viewModel: MyViewModel) {
    // Recomposition 때마다 호출될 수 있어 위험합니다.
    viewModel.loadData()
    Text("Hello")
}
```

부수 효과 API는 이 작업을 Composition의 생명주기(진입, 키 변경, 이탈)에 맞춰 실행하고 정리해 줍니다.

## LaunchedEffect

LaunchedEffect는 Composition에 진입할 때 코루틴을 시작하고, Composition을 떠나거나 key가 바뀌면 그 코루틴을 취소한 뒤 새로 시작합니다. suspend 함수를 호출해야 할 때 사용합니다.

```kotlin
@Composable
fun UserScreen(userId: String, viewModel: UserViewModel) {
    LaunchedEffect(userId) {
        viewModel.load(userId)
    }
    // UI ...
}
```

- `userId`가 바뀌면 이전 코루틴은 취소되고 새 `userId`로 다시 실행됩니다.
- `LaunchedEffect(Unit)`처럼 상수를 key로 주면 Composition에 처음 진입할 때 한 번만 실행됩니다.
- 스낵바 표시처럼 suspend 함수가 필요한 UI 이벤트 처리에도 쓰입니다.

key를 어떻게 지정하느냐가 핵심입니다. 블록 안에서 사용하는 값이 바뀔 때 다시 실행되어야 한다면 그 값을 key로 넘겨야 합니다. 반대로 최신 값만 읽고 싶고 재시작은 원하지 않는다면 `rememberUpdatedState`를 함께 사용합니다.

```kotlin
@Composable
fun TimerScreen(onTimeout: () -> Unit) {
    val currentOnTimeout by rememberUpdatedState(onTimeout)

    LaunchedEffect(Unit) {
        delay(3000)
        currentOnTimeout()
    }
}
```

## DisposableEffect

DisposableEffect는 리스너 등록, 콜백 등록처럼 **정리(cleanup)가 필요한 작업**에 사용합니다. 반드시 마지막에 `onDispose { }` 블록을 반환해야 하며, 이 블록은 key가 바뀌거나 Composition을 떠날 때 실행됩니다.

```kotlin
@Composable
fun LifecycleObserverEffect(
    lifecycleOwner: LifecycleOwner,
    onStart: () -> Unit
) {
    val currentOnStart by rememberUpdatedState(onStart)

    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            if (event == Lifecycle.Event.ON_START) currentOnStart()
        }
        lifecycleOwner.lifecycle.addObserver(observer)

        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }
}
```

- 등록과 해제가 짝을 이루는 작업에 적합합니다.
- 블록 자체는 suspend가 아니므로 코루틴이 필요하면 LaunchedEffect를 사용합니다.
- `onDispose`를 생략하면 컴파일 오류가 납니다. 정리할 것이 없다면 DisposableEffect가 아니라 다른 API를 쓰는 편이 맞습니다.

## SideEffect

SideEffect는 **매 성공적인 Recomposition 이후** 실행됩니다. key가 없고, 정리 단계도 없습니다. Compose가 관리하지 않는 객체에 Compose의 상태를 매번 공유해야 할 때 사용합니다.

```kotlin
@Composable
fun AnalyticsScreen(user: User, analytics: Analytics) {
    SideEffect {
        analytics.setUserProperty("user_type", user.type)
    }
    // UI ...
}
```

- Composition이 성공적으로 적용된 뒤에 실행되므로, 취소되거나 폐기된 Composition의 값이 외부로 새어 나가는 일을 막아 줍니다.
- 매번 실행되므로 무거운 작업을 넣으면 안 됩니다.
- 외부 객체의 값을 현재 상태와 맞추는 용도가 대표적입니다.

## 세 가지 비교

| 구분 | LaunchedEffect | DisposableEffect | SideEffect |
|---|---|---|---|
| 실행 시점 | 진입 시, key 변경 시 | 진입 시, key 변경 시 | 성공한 Recomposition 이후마다 |
| key | 필요 | 필요 | 없음 |
| 코루틴 | 사용 가능(suspend 호출) | 직접 제공하지 않음 | 직접 제공하지 않음 |
| 정리 | 코루틴 취소 | `onDispose` 필수 | 없음 |
| 대표 용도 | 비동기 로딩, 일회성 이벤트 | 리스너·옵저버 등록/해제 | 외부 객체에 상태 공유 |

## 선택 기준

1. suspend 함수를 호출해야 한다면 LaunchedEffect를 씁니다.
2. 등록하고 나중에 해제해야 하는 대상이 있다면 DisposableEffect를 씁니다.
3. 매 Recomposition 후 외부 객체를 현재 상태와 맞춰야 한다면 SideEffect를 씁니다.
4. 부수 효과가 사용자 이벤트(클릭 등)에서 시작된다면 Effect가 아니라 이벤트 콜백 안에서 처리하는 것이 자연스럽습니다.

## 자주 하는 실수

- **key를 잘못 지정**: 블록 안에서 쓰는 값이 바뀌어도 key가 `Unit`이면 이전 값으로 동작합니다. 값이 바뀔 때 재시작해야 하는지, 최신 값만 읽으면 되는지(`rememberUpdatedState`)를 구분해야 합니다.
- **DisposableEffect에서 비동기 작업 시작**: 블록은 suspend 컨텍스트가 아니므로, 코루틴이 필요하면 LaunchedEffect로 옮기는 것이 안전합니다.
- **SideEffect에 무거운 작업 배치**: Recomposition마다 실행되므로 로그 전송이나 네트워크 호출을 넣으면 반복 실행됩니다.

## 정리

세 API 모두 Composable 본문에서 직접 하기 어려운 작업을 Composition 생명주기에 맞춰 실행해 주는 도구입니다. 비동기 작업은 LaunchedEffect, 등록과 해제는 DisposableEffect, 매 Recomposition 후 외부 상태 동기화는 SideEffect로 나누어 보면 선택이 쉬워집니다. 세부 동작과 이후 변경 사항은 Android 공식 문서의 Compose side-effects 항목에서 확인하는 것이 좋습니다.
