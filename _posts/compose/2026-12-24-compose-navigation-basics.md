---
layout: post
title: Compose Navigation 기본 사용법
description: "Navigation Compose의 NavController, NavHost, route 개념과 인자 전달, 백스택 처리 방법을 기본 예제로 정리합니다."
modified: 2026-12-24
tags: [Compose, Navigation, NavHost, NavController]
categories: [개발, Compose]
permalink: "/compose/compose-navigation-basics/"
---

Jetpack Compose에서는 Fragment 없이 Composable 함수만으로 화면을 구성하기 때문에, 화면 간 이동도 Navigation Compose 라이브러리로 처리합니다. 이 글에서는 NavController, NavHost, route라는 세 가지 핵심 개념과 인자 전달, 백스택 처리의 기본 사용법을 정리합니다.

예제는 문자열 route를 사용하는 가장 기본적인 방식입니다. 라이브러리 버전에 따라 타입 안전한 route 방식 등 추가 API가 제공될 수 있으므로, 사용 중인 버전의 공식 문서도 함께 확인하시기 바랍니다.

## 의존성 추가

모듈의 `build.gradle.kts`에 Navigation Compose 의존성을 추가합니다. 버전은 공식 릴리스 페이지에서 최신 안정 버전을 확인해 넣습니다.

```kotlin
dependencies {
    implementation("androidx.navigation:navigation-compose:<version>")
}
```

## 핵심 구성 요소

| 구성 요소 | 역할 |
|---|---|
| `NavController` | 현재 위치와 백스택을 관리하고, 화면 이동을 요청하는 객체 |
| `NavHost` | route에 맞는 Composable을 화면에 표시하는 컨테이너 |
| route | 목적지(화면)를 구분하는 문자열 경로 |

`NavController`는 `rememberNavController()`로 만들며, 보통 앱의 최상위 Composable에서 한 번 만들어 `NavHost`에 전달합니다.

## 기본 NavHost 구성

홈 화면과 상세 화면 두 개를 가진 가장 단순한 구성입니다.

```kotlin
@Composable
fun AppNavHost() {
    val navController = rememberNavController()

    NavHost(navController = navController, startDestination = "home") {
        composable("home") {
            HomeScreen(onItemClick = { navController.navigate("detail") })
        }
        composable("detail") {
            DetailScreen(onBack = { navController.popBackStack() })
        }
    }
}
```

`startDestination`은 앱이 처음 보여줄 route입니다. `composable("route") { ... }` 블록 안에 해당 화면의 Composable을 작성합니다.

여기서 중요한 설계 포인트가 하나 있습니다. 개별 화면 Composable에는 `NavController`를 직접 넘기지 않고, 위 예제처럼 `onItemClick`, `onBack` 같은 람다만 전달하는 편이 좋습니다. 화면이 내비게이션 구현에 의존하지 않게 되어 Preview와 테스트가 쉬워집니다.

## 인자 전달

route에 `{name}` 형태의 자리표시자를 두고, `navArgument`로 타입을 지정합니다.

```kotlin
NavHost(navController = navController, startDestination = "home") {
    composable("home") {
        HomeScreen(onItemClick = { id -> navController.navigate("detail/$id") })
    }
    composable(
        route = "detail/{itemId}",
        arguments = listOf(navArgument("itemId") { type = NavType.IntType })
    ) { backStackEntry ->
        val itemId = backStackEntry.arguments?.getInt("itemId") ?: 0
        DetailScreen(itemId = itemId)
    }
}
```

인자는 목적지를 식별하는 데 필요한 가벼운 값(ID 등)만 넘기는 것이 좋습니다. 객체 전체나 큰 데이터를 route에 담으면 문자열 길이, 직렬화, 프로세스 복원 측면에서 문제가 생기기 쉽습니다. 상세 데이터는 ID로 ViewModel이나 저장소에서 다시 조회하는 방식이 일반적입니다.

선택 인자가 필요하면 쿼리 파라미터 형태(`detail?tab={tab}`)와 `defaultValue`를 함께 사용할 수 있습니다.

## 백스택 다루기

`navigate()`는 새 목적지를 백스택 위에 쌓고, `popBackStack()`은 현재 목적지를 꺼냅니다. 로그인 화면처럼 이동 후 되돌아오면 안 되는 화면은 `navigate`의 옵션으로 제거할 수 있습니다.

```kotlin
navController.navigate("home") {
    popUpTo("login") { inclusive = true }
}
```

`popUpTo("login") { inclusive = true }`는 백스택에서 `login`까지(자기 자신 포함) 제거한 뒤 `home`으로 이동한다는 뜻입니다. 하단 탭처럼 같은 화면이 중복으로 쌓이는 것을 막으려면 `launchSingleTop = true`를 함께 사용합니다.

```kotlin
navController.navigate("search") {
    launchSingleTop = true
}
```

## 현재 위치 확인과 하단 탭

하단 네비게이션 바에서 선택된 탭을 표시하려면 현재 백스택 항목을 관찰합니다.

```kotlin
val navBackStackEntry by navController.currentBackStackEntryAsState()
val currentRoute = navBackStackEntry?.destination?.route
```

`currentRoute`와 각 탭의 route를 비교해 `selected` 상태를 결정하면 됩니다. 이 값은 State로 제공되므로 목적지가 바뀌면 자동으로 Recomposition이 일어납니다.

## 정리

- `NavController`가 이동과 백스택을 관리하고, `NavHost`가 route에 맞는 화면을 그린다.
- 화면 Composable에는 `NavController` 대신 이동 이벤트를 람다로 전달해 의존성을 줄인다.
- route 인자에는 ID 같은 가벼운 값만 담고, 상세 데이터는 목적지에서 다시 조회한다.
- `popUpTo`와 `launchSingleTop`으로 백스택이 불필요하게 쌓이는 것을 제어한다.
- 정확한 API와 권장 방식은 사용하는 Navigation 버전에 따라 달라질 수 있으니 공식 문서를 함께 확인한다.
