---
layout: post
title: Kotlin Flow 기초 — cold flow와 hot flow
description: "Kotlin Coroutines Flow의 기본 구조와 cold flow, hot flow의 차이를 코드와 함께 정리합니다. flow 빌더, collect 동작 방식, StateFlow·SharedFlow로 넘어가는 지점까지 다룹니다."
modified: 2026-12-18
tags: [Kotlin, Coroutines, Flow, Android]
categories: [개발, Kotlin]
permalink: "/kotlin/kotlin-flow-cold-hot/"
---

Flow는 코루틴 안에서 값을 여러 번 비동기로 내보내야 할 때 쓰는 타입입니다. suspend 함수가 값 하나를 돌려준다면, Flow는 값의 흐름을 돌려줍니다. 이 글에서는 Flow의 기본 구조를 짚고, 처음 접하면 가장 헷갈리는 cold flow와 hot flow의 차이를 정리합니다.

## Flow의 기본 구조

Flow는 값을 만들어 내보내는 쪽(producer)과 값을 받아 처리하는 쪽(collector)으로 나뉩니다. 가장 기본적인 생성 방법은 `flow` 빌더입니다.

```kotlin
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flow

fun countdown(from: Int): Flow<Int> = flow {
    for (i in from downTo 1) {
        delay(1_000)
        emit(i)
    }
}
```

`emit`으로 값을 내보내고, 받는 쪽에서는 `collect`를 호출합니다. `collect`는 suspend 함수이므로 코루틴 안에서 호출해야 합니다.

```kotlin
suspend fun main() {
    countdown(3).collect { value ->
        println("받은 값: $value")
    }
}
```

중간에 `map`, `filter` 같은 연산자를 붙여 값을 가공할 수 있습니다. 이런 연산자는 컬렉션의 연산자와 이름이 비슷하지만, 값이 도착할 때마다 하나씩 처리된다는 점이 다릅니다.

```kotlin
countdown(5)
    .filter { it % 2 == 1 }
    .map { "남은 시간: $it" }
    .collect { println(it) }
```

## cold flow: 구독해야 시작된다

`flow { }` 빌더로 만든 Flow는 cold flow입니다. 핵심 성질은 두 가지입니다.

- `collect`를 호출하기 전에는 블록 안의 코드가 실행되지 않습니다.
- `collect`를 호출할 때마다 블록이 처음부터 다시 실행됩니다.

```kotlin
val numbers = flow {
    println("flow 시작")
    emit(1)
    emit(2)
}

suspend fun main() {
    println("collect 전")
    numbers.collect { println("첫 번째 수집: $it") }
    numbers.collect { println("두 번째 수집: $it") }
}
```

이 코드를 실행하면 "flow 시작"이 수집할 때마다 한 번씩, 모두 두 번 출력됩니다. 수집자마다 독립된 실행이 만들어지기 때문입니다. 수집자가 없으면 아무 일도 일어나지 않고, 수집자가 끝나면 Flow도 끝납니다.

이 성질은 DB 조회나 네트워크 요청처럼 "필요할 때 한 번 실행해서 결과를 흘려보내는" 작업에 잘 맞습니다. 반대로 수집자가 둘이면 같은 작업이 두 번 실행된다는 점은 알고 있어야 합니다.

## hot flow: 수집자와 상관없이 존재한다

hot flow는 수집자가 있든 없든 값을 내보낼 수 있는 Flow입니다. 수집자는 이미 진행 중인 흐름에 중간에 합류하는 방식이고, 여러 수집자가 같은 흐름을 함께 봅니다. 대표적인 구현이 `StateFlow`와 `SharedFlow`입니다.

```kotlin
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow

class CounterHolder {
    private val _count = MutableStateFlow(0)
    val count: StateFlow<Int> = _count

    fun increase() {
        _count.value += 1
    }
}
```

`StateFlow`는 항상 현재 값을 하나 가지고 있어서, 새로 수집을 시작하면 가장 최근 값을 바로 받습니다. 값이 바뀔 때만 새 값이 전달되고, 이전 값과 같은 값을 넣으면 전달되지 않습니다. UI 상태를 표현할 때 주로 쓰는 이유가 여기에 있습니다.

`SharedFlow`는 현재 값을 꼭 가질 필요가 없는 이벤트성 데이터에 적합합니다. 몇 개까지 값을 다시 보내줄지(`replay`)와 버퍼 설정을 생성할 때 정할 수 있습니다. 두 타입의 세부 차이는 별도의 글로 정리할 예정입니다.

## cold와 hot 비교

| 구분 | cold flow | hot flow |
|---|---|---|
| 대표 예 | `flow { }` 빌더 | `StateFlow`, `SharedFlow` |
| 실행 시작 | `collect`를 호출할 때 | 수집자와 무관하게 값을 내보낼 수 있음 |
| 수집자가 여럿일 때 | 수집자마다 블록이 새로 실행됨 | 같은 흐름을 함께 공유함 |
| 늦게 합류한 수집자 | 처음부터 전부 받음 | 합류한 이후의 값을 받음 (`StateFlow`는 최신 값부터) |
| 적합한 용도 | 일회성 조회, 데이터 변환 파이프라인 | 화면 상태, 여러 곳에서 구독하는 이벤트 |

## cold flow를 hot flow로 바꾸기

cold flow를 여러 곳에서 구독하면서 업스트림 작업은 한 번만 실행하고 싶을 때가 있습니다. 이때 `stateIn`이나 `shareIn` 연산자로 cold flow를 hot flow로 바꿀 수 있습니다.

```kotlin
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.stateIn

fun Flow<Int>.asState(scope: CoroutineScope): StateFlow<Int> =
    stateIn(
        scope = scope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = 0
    )
```

`SharingStarted.WhileSubscribed(5_000)`는 구독자가 없어진 뒤 5초 동안은 업스트림을 유지하고, 그 이후에는 멈추라는 뜻입니다. 화면 회전처럼 짧게 구독이 끊겼다 이어지는 경우에 업스트림을 불필요하게 다시 시작하지 않도록 하는 설정으로 자주 쓰입니다. 어떤 값을 쓸지는 앱의 요구사항에 맞춰 정하면 됩니다.

## 사용할 때 주의할 점

- **Flow는 값을 만드는 컨텍스트를 바꾸려면 `flowOn`을 씁니다.** `flow { }` 안에서 `withContext`로 컨텍스트를 바꿔 `emit`하면 예외가 발생합니다.
- **`collect`는 끝날 때까지 코루틴을 붙잡습니다.** 끝나지 않는 hot flow를 수집하면 그 아래 코드는 실행되지 않습니다. 같은 코루틴에서 여러 Flow를 수집하려면 각각 `launch`로 나눠야 합니다.
- **Android에서는 수명 주기를 고려해 수집합니다.** 화면이 보이지 않을 때도 수집을 계속하면 자원을 낭비하므로, `repeatOnLifecycle` 같은 수명 주기 연동 API를 함께 사용하는 것이 일반적입니다.
- **cold flow의 중복 실행을 의식합니다.** 같은 cold flow를 여러 곳에서 수집하면 네트워크 호출 등이 그만큼 반복됩니다.

## 정리

- Flow는 비동기로 여러 값을 내보내는 타입이고, `flow { }`로 만들어 `collect`로 받습니다.
- cold flow는 수집할 때 시작되고, 수집자마다 처음부터 독립적으로 실행됩니다.
- hot flow(`StateFlow`, `SharedFlow`)는 수집자와 무관하게 존재하며 여러 수집자가 같은 흐름을 공유합니다.
- cold flow를 공유해야 한다면 `stateIn`, `shareIn`으로 hot flow로 바꿀 수 있습니다.
