---
layout: post
title: Kotlin sealed class와 sealed interface 활용
description: "sealed class와 sealed interface가 무엇이고 enum과 어떻게 다른지, when 식의 완전성 검사와 UI 상태 모델링에 어떻게 쓰는지 정리합니다."
modified: 2026-12-30
tags: [Kotlin, Sealed, Android, when]
categories: [개발, Kotlin]
permalink: "/kotlin/kotlin-sealed-class-interface/"
---

sealed class와 sealed interface는 "가능한 하위 타입이 정해져 있는 계층"을 표현하는 Kotlin 기능입니다. 이 글에서는 sealed 타입이 무엇이고 enum과 무엇이 다른지, `when`과 함께 쓸 때 어떤 이점이 있는지, 그리고 Android에서 UI 상태를 모델링할 때 어떻게 활용하는지 정리합니다.

## sealed 타입이란

sealed로 선언한 클래스나 인터페이스는 하위 타입을 같은 패키지, 같은 모듈 안에서만 만들 수 있습니다. 컴파일러가 하위 타입의 전체 목록을 알고 있다는 뜻입니다.

```kotlin
sealed class Result {
    data class Success(val data: String) : Result()
    data class Error(val message: String) : Result()
    object Loading : Result()
}
```

`Result`를 상속하는 클래스는 이 패키지와 모듈 밖에서는 추가할 수 없습니다. 이 제약 덕분에 "이 타입이 될 수 있는 경우는 이것들뿐이다"라는 사실을 컴파일러가 보장해 줍니다. 참고로 sealed class 자체는 추상 클래스이므로 직접 인스턴스를 만들 수 없습니다.

## when 식과 완전성 검사

sealed 타입의 가장 큰 장점은 `when`을 식(expression)으로 쓸 때 모든 경우를 처리했는지 컴파일러가 검사해 준다는 점입니다.

```kotlin
fun render(result: Result): String = when (result) {
    is Result.Success -> "성공: ${result.data}"
    is Result.Error -> "실패: ${result.message}"
    Result.Loading -> "불러오는 중"
}
```

`else` 분기가 없어도 컴파일됩니다. 나중에 `Result`에 새 하위 타입을 추가하면, 이 `when`을 쓰는 모든 곳에서 컴파일 오류가 나서 처리를 빠뜨리지 않게 됩니다. 반대로 `else`를 습관적으로 붙이면 이 검사를 스스로 포기하는 셈이므로, sealed 타입을 다룰 때는 가급적 `else`를 쓰지 않는 편이 좋습니다.

`is` 검사를 통과한 분기에서는 스마트 캐스트가 적용되어 `result.data`처럼 하위 타입의 프로퍼티에 바로 접근할 수 있습니다.

## enum과의 차이

가능한 값이 고정되어 있다는 점에서 enum과 비슷하지만 성격이 다릅니다.

| 구분 | enum class | sealed class / interface |
|---|---|---|
| 인스턴스 | 상수마다 정확히 하나 | 하위 타입마다 여러 개 생성 가능 |
| 상태(프로퍼티) | 모든 상수가 같은 형태 | 하위 타입마다 서로 다른 프로퍼티 보유 |
| 하위 타입 | 상수만 존재 | 클래스, 데이터 클래스, object 등 자유롭게 구성 |
| 적합한 용도 | 단순한 고정 값 집합 (요일, 방향 등) | 종류마다 담는 데이터가 다른 경우 (결과, 이벤트, 상태 등) |

값에 따라 들고 있는 데이터가 달라져야 한다면 enum으로는 표현하기 어렵고, sealed 타입이 어울립니다. 위 `Result`에서 `Success`는 데이터를, `Error`는 메시지를 가지는 것이 그 예입니다.

## sealed interface

sealed interface는 같은 아이디어를 인터페이스에 적용한 것입니다. 클래스는 상속을 하나만 할 수 있지만 인터페이스는 여러 개를 구현할 수 있으므로, 하나의 타입이 여러 sealed 계층에 속해야 할 때 유용합니다.

```kotlin
sealed interface UiEvent
sealed interface Loggable

data class ShowToast(val message: String) : UiEvent, Loggable
object NavigateBack : UiEvent
```

`ShowToast`는 `UiEvent`이면서 동시에 `Loggable`입니다. sealed class로는 이렇게 두 계층에 동시에 속하게 만들 수 없습니다. 또한 sealed interface는 상태(필드)를 가질 필요가 없는 계층에 적합하고, 공통 필드나 생성자 로직이 필요하면 sealed class가 편합니다.

## Android에서 UI 상태 모델링

화면 상태를 sealed 타입으로 표현하면, 로딩 중이면서 동시에 에러인 것 같은 불가능한 조합을 타입 수준에서 막을 수 있습니다.

```kotlin
sealed interface UserUiState {
    object Loading : UserUiState
    data class Success(val names: List<String>) : UserUiState
    data class Error(val message: String) : UserUiState
}
```

ViewModel은 이 타입의 값을 `StateFlow`로 노출하고, 화면에서는 `when`으로 상태별 UI를 그립니다.

```kotlin
@Composable
fun UserScreen(state: UserUiState) {
    when (state) {
        UserUiState.Loading -> Text("불러오는 중")
        is UserUiState.Success -> Text("${state.names.size}명")
        is UserUiState.Error -> Text(state.message)
    }
}
```

`when`을 구문(statement)으로 쓰는 경우에도 sealed 타입에 대해서는 모든 경우를 다루지 않으면 컴파일 오류가 나므로, 새 상태를 추가했을 때 화면 코드에서 누락을 바로 알 수 있습니다.

## 사용할 때 주의할 점

- **하위 타입 위치**: 하위 타입은 같은 패키지, 같은 모듈 안에 있어야 합니다. 라이브러리로 배포한 sealed 타입은 사용하는 쪽에서 확장할 수 없습니다.
- **object와 data object**: 값이 없는 상태는 `object`로 선언합니다. `toString()` 출력 등을 보기 좋게 하려면 `data object`를 쓸 수 있지만, 지원하는 Kotlin 버전을 확인한 뒤 사용하시기 바랍니다.
- **과도한 계층화 지양**: 경우가 두세 개뿐이고 데이터가 없다면 enum이 더 단순합니다. 데이터가 달라질 때 sealed로 옮겨도 늦지 않습니다.
- **외부 입력과의 변환**: 서버 응답처럼 외부에서 오는 값은 알 수 없는 종류가 올 수 있으므로, sealed 타입으로 변환하는 지점에서 예외 상황을 어떻게 처리할지 정해 두어야 합니다.

## 정리

- sealed 타입은 하위 타입이 컴파일 시점에 모두 알려진 계층을 만듭니다.
- `when`과 함께 쓰면 새 하위 타입 추가 시 처리 누락을 컴파일러가 알려 줍니다.
- 종류마다 담는 데이터가 다르면 enum보다 sealed가 맞고, 여러 계층에 속해야 하거나 상태가 필요 없으면 sealed interface가 편합니다.
- UI 상태, 이벤트, 결과 타입처럼 "경우가 정해진 모델"을 표현할 때 특히 효과적입니다.
