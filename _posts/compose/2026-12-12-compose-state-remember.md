---
layout: post
title: Compose State와 remember, rememberSaveable 정리
description: "Compose에서 상태가 바뀌면 화면이 다시 그려지는 원리와, remember·rememberSaveable·상태 호이스팅의 차이를 예제 코드로 정리합니다."
modified: 2026-12-12
tags: [Compose, State, remember, rememberSaveable, 상태 호이스팅]
categories: [개발, Compose]
permalink: "/compose/compose-state-remember/"
---

Compose는 선언형 UI이기 때문에 화면을 직접 수정하지 않고, 상태(State)가 바뀌면 그 상태를 읽는 Composable을 다시 실행해서 UI를 갱신합니다. 이 글에서는 그 기반이 되는 `State`, `mutableStateOf`, `remember`, `rememberSaveable`이 각각 무엇을 책임지는지 정리합니다.

특히 "remember를 썼는데 화면을 돌리면 값이 사라진다", "값을 바꿨는데 화면이 안 바뀐다" 같은 상황이 왜 생기는지를 중심으로 설명합니다.

## State와 Recomposition

Compose에서 상태는 `MutableState<T>`로 표현합니다. Composable이 이 값을 읽으면 Compose가 읽은 위치를 기억해 두었다가, 값이 바뀌면 해당 Composable을 다시 실행(Recomposition)합니다.

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }

    Button(onClick = { count++ }) {
        Text("클릭 횟수: $count")
    }
}
```

`count++`로 값이 바뀌면 `count`를 읽는 `Text`가 있는 범위가 다시 실행되고, 새 값으로 화면이 갱신됩니다.

여기서 중요한 점은 일반 변수는 Compose가 변화를 추적하지 못한다는 것입니다. `var count = 0`처럼 선언하고 값을 바꾸면 값은 바뀌어도 Recomposition이 일어나지 않아 화면은 그대로입니다. 화면에 영향을 주는 값은 `mutableStateOf` 같은 관찰 가능한 상태로 만들어야 합니다.

## remember가 하는 일

Composable 함수는 Recomposition 때마다 처음부터 다시 실행됩니다. 그래서 함수 안에서 `mutableStateOf(0)`만 호출하면 매번 0으로 초기화됩니다. `remember`는 계산 결과를 Composition에 저장해 두고, Recomposition 때는 저장된 값을 그대로 돌려줍니다.

```kotlin
@Composable
fun Broken() {
    // remember가 없으면 Recomposition마다 0으로 초기화됩니다.
    var count by mutableStateOf(0)
    Button(onClick = { count++ }) { Text("$count") }
}
```

`remember`에는 key를 줄 수도 있습니다. key가 바뀌면 저장된 값을 버리고 계산을 다시 합니다.

```kotlin
@Composable
fun UserGreeting(userId: String) {
    val greeting = remember(userId) { "안녕하세요, $userId 님" }
    Text(greeting)
}
```

다만 `remember`가 저장하는 곳은 Composition입니다. 해당 Composable이 화면에서 사라지면 값도 함께 버려지고, Activity가 재생성되는 경우에도 Composition이 새로 만들어지므로 값이 유지되지 않습니다.

## rememberSaveable로 상태 보존하기

화면 회전, 다크 모드 전환, 프로세스 종료 후 복원 같은 상황에서도 값을 유지하려면 `rememberSaveable`을 사용합니다. 내부적으로 Bundle에 값을 저장하기 때문에, Bundle에 넣을 수 있는 타입(기본형, String, Parcelable, Serializable 등)은 그대로 쓸 수 있습니다.

```kotlin
@Composable
fun SearchField() {
    var query by rememberSaveable { mutableStateOf("") }

    TextField(
        value = query,
        onValueChange = { query = it },
        label = { Text("검색어") }
    )
}
```

Bundle에 바로 넣을 수 없는 타입은 `Saver`를 직접 만들어 넘기면 됩니다. 간단한 데이터 클래스라면 `listSaver`나 `mapSaver`를 쓰는 방법도 있습니다.

```kotlin
data class Person(val name: String, val age: Int)

val PersonSaver = listSaver<Person, Any>(
    save = { listOf(it.name, it.age) },
    restore = { Person(it[0] as String, it[1] as Int) }
)

@Composable
fun PersonEditor() {
    var person by rememberSaveable(stateSaver = PersonSaver) {
        mutableStateOf(Person("홍길동", 20))
    }
    // ...
}
```

Bundle에는 크기 제한이 있으므로 큰 리스트나 비트맵처럼 무거운 데이터를 `rememberSaveable`에 넣는 것은 피하는 편이 좋습니다. 그런 데이터는 ViewModel이나 저장소 계층에서 관리하고, `rememberSaveable`에는 ID나 스크롤 위치처럼 가벼운 UI 상태만 두는 것이 일반적입니다.

## 세 가지 저장 방식 비교

| 구분 | 값이 유지되는 범위 | 대표 용도 |
|---|---|---|
| 일반 변수 | Recomposition마다 초기화 | 화면에 영향이 없는 임시 계산 |
| `remember` | Composition이 살아 있는 동안 | 애니메이션 상태, 일시적인 UI 상태 |
| `rememberSaveable` | 화면 회전·프로세스 복원까지 | 입력 중인 텍스트, 선택된 탭 |
| ViewModel | 화면 회전 및 화면 수명 동안 | 비즈니스 로직과 관련된 상태 |

어디까지 유지해야 하는 상태인지를 먼저 생각하고 저장 방식을 고르면 됩니다.

## 상태 호이스팅

상태를 Composable 내부에 두면 편하지만, 재사용과 테스트가 어려워집니다. 상태 호이스팅(State Hoisting)은 상태를 직접 갖지 않고 `value`와 `onValueChange`를 파라미터로 받도록 바꾸는 패턴입니다.

```kotlin
@Composable
fun NameInput(
    name: String,
    onNameChange: (String) -> Unit,
    modifier: Modifier = Modifier
) {
    TextField(
        value = name,
        onValueChange = onNameChange,
        modifier = modifier
    )
}

@Composable
fun ProfileScreen() {
    var name by rememberSaveable { mutableStateOf("") }
    NameInput(name = name, onNameChange = { name = it })
}
```

이렇게 하면 `NameInput`은 상태를 보여주고 이벤트를 위로 올려보내는 역할만 하게 됩니다. 상태를 읽는 쪽과 바꾸는 쪽이 한 곳에 모여 있어서 데이터 흐름을 따라가기 쉽고, 같은 Composable을 다른 화면에서 다른 상태 저장 방식으로 재사용할 수도 있습니다. 호이스팅할 위치는 그 상태를 읽거나 바꾸는 Composable들의 가장 가까운 공통 부모로 잡는 것이 기본 원칙입니다.

## 자주 하는 실수

- **리스트를 mutableStateOf에 담고 내부만 수정**: `mutableStateOf(mutableListOf(...))`에서 리스트 안의 원소만 바꾸면 Compose는 변화를 감지하지 못합니다. `mutableStateListOf`를 쓰거나, 새 리스트를 만들어 값을 교체해야 합니다.
- **remember 없이 객체 생성**: 매 Recomposition마다 새 객체가 만들어져 상태가 초기화되거나 불필요한 비용이 듭니다.
- **rememberSaveable에 저장할 수 없는 타입 사용**: Bundle에 넣을 수 없는 타입을 쓰면 런타임에 예외가 발생할 수 있으므로 `Saver`를 지정해야 합니다.
- **상태를 너무 높은 곳에 호이스팅**: 화면 전체가 불필요하게 다시 그려질 수 있으니 필요한 범위까지만 올리는 것이 좋습니다.

## 정리

- 화면에 영향을 주는 값은 `mutableStateOf`로 만들어야 Recomposition이 일어납니다.
- `remember`는 Recomposition 사이에 값을 유지하지만, Activity 재생성에서는 사라집니다.
- `rememberSaveable`은 화면 회전과 프로세스 복원까지 값을 유지하며, 가벼운 UI 상태에 적합합니다.
- 상태는 가능한 한 호이스팅해서 Composable을 상태가 없는 형태로 만들면 재사용과 테스트가 쉬워집니다.
