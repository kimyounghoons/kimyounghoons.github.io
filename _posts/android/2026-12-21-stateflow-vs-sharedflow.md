---
layout: post
title: StateFlow와 SharedFlow 비교
description: "Kotlin Coroutines의 StateFlow와 SharedFlow가 어떻게 다른지 정리합니다. 초기값, replay, 중복 값 처리, 일회성 이벤트 전달, Android에서 수집하는 방법까지 코드와 함께 다룹니다."
modified: 2026-12-21
tags: [Kotlin, Coroutines, StateFlow, SharedFlow, Android]
categories: [개발, Kotlin]
permalink: "/kotlin/stateflow-vs-sharedflow/"
---

StateFlow와 SharedFlow는 둘 다 여러 수집자(collector)에게 값을 나눠 주는 hot flow입니다. 생김새가 비슷해서 처음에는 아무거나 써도 될 것처럼 보이지만, 값을 보관하는 방식과 중복 값을 다루는 방식이 달라서 용도가 확실히 갈립니다. 이 글에서는 두 타입의 동작 차이를 비교하고, 화면 상태와 일회성 이벤트에 각각 무엇을 쓰면 좋은지 정리합니다.

## StateFlow: 현재 상태를 들고 있는 flow

StateFlow는 이름 그대로 "상태"를 표현하는 데 맞춰져 있습니다. 핵심 특징은 다음과 같습니다.

- 생성할 때 **초기값이 반드시 필요**합니다. 값이 없는 상태가 존재하지 않습니다.
- `value` 프로퍼티로 현재 값을 언제든 동기적으로 읽을 수 있습니다.
- 새 수집자가 붙으면 **가장 최근 값을 즉시 받습니다.**
- 값이 빠르게 여러 번 바뀌면 중간 값은 건너뛰고 최신 값만 전달됩니다(conflation).
- 이전 값과 `equals`로 비교해 **같은 값을 다시 넣으면 수집자에게 전달되지 않습니다.**
- 완료되지 않습니다. 수집은 수집하는 코루틴이 취소될 때까지 계속됩니다.

```kotlin
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update

class CounterViewModel {
    private val _count = MutableStateFlow(0)
    val count: StateFlow<Int> = _count.asStateFlow()

    fun increment() {
        _count.update { it + 1 }
    }
}
```

`MutableStateFlow`는 내부에서만 쓰고, 밖으로는 `asStateFlow()`로 읽기 전용 `StateFlow`만 노출하는 것이 일반적인 패턴입니다. 여러 코루틴이 같은 값을 갱신할 수 있다면 `_count.value = _count.value + 1` 대신 `update`를 쓰는 편이 안전합니다. `update`는 값을 읽고 쓰는 과정을 원자적으로 처리해 줍니다.

## SharedFlow: 값을 여러 수집자에게 방송하는 flow

SharedFlow는 "상태"가 아니라 "값의 흐름"을 여러 수집자에게 나눠 주는 데 초점이 있습니다. 동작을 정하는 설정값이 StateFlow보다 많습니다.

```kotlin
import kotlinx.coroutines.channels.BufferOverflow
import kotlinx.coroutines.flow.MutableSharedFlow

val events = MutableSharedFlow<String>(
    replay = 0,
    extraBufferCapacity = 0,
    onBufferOverflow = BufferOverflow.SUSPEND
)
```

| 설정 | 의미 |
|---|---|
| `replay` | 새 수집자에게 다시 전달해 줄 최근 값의 개수. 기본값은 0 |
| `extraBufferCapacity` | replay 외에 추가로 보관할 버퍼 크기 |
| `onBufferOverflow` | 버퍼가 가득 찼을 때의 정책. `SUSPEND`, `DROP_OLDEST`, `DROP_LATEST` |

기본값(`replay = 0`)으로 만들면 **수집자가 없는 동안 emit된 값은 아무에게도 전달되지 않고 사라집니다.** 새 수집자도 과거 값을 받지 못하고, 구독한 이후에 emit되는 값만 받습니다. 초기값이 없고 `value` 프로퍼티도 없으며, 같은 값을 연속으로 emit해도 모두 전달됩니다.

`emit`은 suspend 함수라서 버퍼가 가득 차고 느린 수집자가 있으면 기본 정책(`SUSPEND`)에서는 기다립니다. suspend 함수 바깥에서는 `tryEmit`을 쓸 수 있는데, 버퍼 정책에 따라 false를 돌려줄 수 있으므로 반환값을 확인해야 합니다.

## 한눈에 비교

| 구분 | StateFlow | SharedFlow |
|---|---|---|
| 초기값 | 필수 | 없음 |
| 현재 값 접근 | `value`로 가능 | 불가 |
| 새 수집자에게 | 최신 값 1개를 항상 전달 | `replay` 설정만큼 전달 (기본 0) |
| 같은 값 연속 emit | 무시됨 (`equals` 비교) | 모두 전달됨 |
| 버퍼 설정 | 고정 | `replay`, `extraBufferCapacity`, 오버플로 정책 |
| 어울리는 용도 | 화면 상태, 설정값 | 이벤트, 알림 스트림 |

StateFlow는 SharedFlow의 특수한 형태로 볼 수 있습니다. 대략 "최신 값 1개를 replay하고, 오래된 값은 버리며, 같은 값은 걸러내는 SharedFlow"에 초기값과 `value`가 붙은 것으로 이해하면 됩니다.

## 일회성 이벤트에는 무엇을 쓸까

토스트 표시나 화면 이동처럼 **한 번만 처리되어야 하는 이벤트**를 StateFlow로 전달하면 문제가 생기기 쉽습니다.

- StateFlow는 새 수집자에게 최신 값을 다시 전달합니다. 화면 회전으로 수집이 다시 시작되면 이미 처리한 이벤트가 또 처리될 수 있습니다.
- 같은 이벤트 값을 두 번 연속 넣으면 두 번째는 `equals`로 같다고 판단되어 전달되지 않습니다.

그렇다고 `replay = 0`인 SharedFlow가 완벽한 것도 아닙니다. 수집자가 없는 순간(예: 화면이 백그라운드에 있는 동안)에 emit된 이벤트는 사라집니다. 이벤트를 놓치면 안 된다면 `Channel`을 `receiveAsFlow()`로 노출하는 방법도 있고, 이벤트를 상태로 바꿔 "처리했음"을 ViewModel에 알려 주는 방식도 있습니다. 어느 쪽이 맞는지는 이벤트를 놓쳐도 되는지, 한 번만 처리되어야 하는지에 따라 정해집니다. 정답이 하나로 정해져 있지 않으므로 앱의 요구사항에 맞춰 고르는 것이 좋습니다.

## cold flow를 hot flow로 바꾸기

repository가 돌려주는 cold flow를 화면 상태로 쓰고 싶을 때는 `stateIn`이나 `shareIn`으로 hot flow로 바꿀 수 있습니다.

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.stateIn

class UserViewModel(userNames: Flow<List<String>>) : ViewModel() {
    val names: StateFlow<List<String>> = userNames.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = emptyList()
    )
}
```

`SharingStarted.WhileSubscribed(5_000)`은 수집자가 모두 사라진 뒤에도 5초 동안은 upstream을 유지합니다. 화면 회전처럼 짧은 구독 공백에서 upstream을 다시 시작하지 않기 위한 설정으로 자주 쓰이며, 시간 값은 앱 상황에 맞게 조정하면 됩니다. `shareIn`은 같은 방식으로 SharedFlow를 만들고, `stateIn`과 달리 초기값을 받지 않고 `replay` 개수를 지정합니다.

## Android에서 수집할 때 주의할 점

hot flow는 수집을 멈추지 않으면 계속 값을 받습니다. 화면이 보이지 않는 동안에도 수집을 이어 가면 불필요한 작업이 늘어날 수 있으므로, 생명주기에 맞춰 수집하는 것이 좋습니다.

```kotlin
// Activity 또는 Fragment
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.names.collect { names ->
            render(names)
        }
    }
}
```

Compose에서는 `lifecycle-runtime-compose` 라이브러리의 `collectAsStateWithLifecycle()`로 StateFlow를 State로 바꿔 쓸 수 있습니다.

```kotlin
@Composable
fun UserListScreen(viewModel: UserViewModel) {
    val names by viewModel.names.collectAsStateWithLifecycle()
    // names로 UI 구성
}
```

## 정리

- 화면 상태처럼 "지금 값"이 의미 있는 데이터는 StateFlow가 맞습니다. 초기값이 있고, 새 수집자가 최신 값을 바로 받으며, 같은 값은 걸러집니다.
- 값의 흐름 자체를 전달하거나 같은 값도 매번 전달해야 한다면 SharedFlow를 쓰고, `replay`와 버퍼 정책으로 동작을 조절합니다.
- 일회성 이벤트는 StateFlow로 전달하면 중복 처리나 누락이 생길 수 있습니다. SharedFlow, Channel, 상태로 바꾸는 방식의 특성을 알고 요구사항에 맞춰 고릅니다.
- cold flow는 `stateIn`, `shareIn`으로 hot flow로 바꿀 수 있고, 수집은 생명주기에 맞춰 시작하고 멈춥니다.
