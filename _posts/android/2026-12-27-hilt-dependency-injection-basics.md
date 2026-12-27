---
layout: post
title: Hilt로 의존성 주입 시작하기
description: "의존성 주입이 왜 필요한지부터 Hilt의 핵심 어노테이션(@HiltAndroidApp, @AndroidEntryPoint, @Inject, @Module, @Provides, @Binds)까지 기본 흐름을 정리합니다."
modified: 2026-12-27
tags: [Android, Hilt, DI, Dagger, Kotlin]
categories: [개발, Android]
permalink: "/android/hilt-dependency-injection-basics/"
---

Hilt는 Dagger 위에 만들어진 Android용 의존성 주입(DI) 라이브러리입니다. 이 글에서는 의존성 주입이 왜 필요한지 짚어 보고, Hilt를 처음 적용할 때 꼭 알아야 하는 어노테이션과 기본 흐름을 정리합니다.

플러그인과 라이브러리의 버전, 정확한 Gradle 설정 문법은 시기에 따라 바뀌므로 이 글에서는 다루지 않습니다. 적용 시에는 Android 공식 문서의 Hilt 가이드에서 현재 권장하는 설정을 확인하시기 바랍니다.

## 의존성 주입이 필요한 이유

어떤 클래스가 다른 클래스를 필요로 할 때, 내부에서 직접 생성하면 두 클래스가 강하게 묶입니다.

```kotlin
class UserRepository {
    private val api = UserApi() // 직접 생성
}
```

이 구조에서는 `UserApi`를 테스트용 가짜 객체로 바꾸기 어렵고, `UserApi`의 생성자가 바뀌면 사용하는 모든 곳을 고쳐야 합니다. 의존성을 밖에서 전달받도록 바꾸면 이 문제가 줄어듭니다.

```kotlin
class UserRepository(private val api: UserApi)
```

이것이 의존성 주입의 기본 아이디어입니다. 다만 클래스가 늘어날수록 객체를 만들어서 넘겨 주는 코드를 직접 관리하기가 번거롭습니다. Hilt는 이 "만들어서 전달하는 일"을 컴파일 시점에 코드를 생성해 대신 처리해 줍니다.

## 기본 설정: Application과 진입점

Hilt를 쓰려면 먼저 `Application` 클래스에 `@HiltAndroidApp`을 붙입니다. 이 어노테이션이 앱 전체에서 쓰는 의존성 컨테이너를 만듭니다.

```kotlin
@HiltAndroidApp
class MyApplication : Application()
```

`AndroidManifest.xml`의 `<application>`에 이 클래스를 `android:name`으로 등록해야 합니다.

Activity, Fragment 같은 Android 클래스에서 주입을 받으려면 `@AndroidEntryPoint`를 붙입니다.

```kotlin
@AndroidEntryPoint
class MainActivity : AppCompatActivity() {

    @Inject
    lateinit var analytics: AnalyticsTracker
}
```

`@Inject`가 붙은 필드는 Hilt가 채워 줍니다. 이런 필드 주입은 시스템이 생성하는 Android 클래스에서 주로 쓰고, 그 밖의 클래스는 생성자 주입을 사용합니다.

## 생성자 주입 — @Inject constructor

직접 만든 클래스는 생성자에 `@Inject`를 붙이면 Hilt가 만드는 방법을 알게 됩니다.

```kotlin
class AnalyticsTracker @Inject constructor() {
    fun track(event: String) { /* ... */ }
}

class UserRepository @Inject constructor(
    private val api: UserApi
) {
    // ...
}
```

`UserRepository`가 필요해지면 Hilt는 `UserApi`가 필요하다는 것을 확인하고, `UserApi`를 만드는 방법을 찾아 먼저 생성합니다. 이렇게 필요한 객체를 연쇄적으로 만들어 주는 것을 의존성 그래프라고 합니다.

## 직접 만들 수 없는 타입 — @Module과 @Provides, @Binds

인터페이스이거나 외부 라이브러리 클래스라면 생성자에 `@Inject`를 붙일 수 없습니다. 이럴 때는 `@Module`로 만드는 방법을 알려 줍니다. 모듈에는 어느 범위에 설치할지를 `@InstallIn`으로 지정합니다.

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideOkHttpClient(): OkHttpClient =
        OkHttpClient.Builder().build()
}
```

`@Provides`는 함수 본문에서 객체를 직접 만들어 반환할 때 씁니다. 인터페이스에 구현체를 연결하기만 하면 될 때는 `@Binds`가 더 간결합니다. `@Binds`는 추상 클래스나 인터페이스의 추상 함수에 붙입니다.

```kotlin
interface UserDataSource

class RemoteUserDataSource @Inject constructor() : UserDataSource

@Module
@InstallIn(SingletonComponent::class)
abstract class DataModule {

    @Binds
    abstract fun bindUserDataSource(
        impl: RemoteUserDataSource
    ): UserDataSource
}
```

| 구분 | @Provides | @Binds |
|---|---|---|
| 용도 | 객체를 직접 만들어 반환 | 인터페이스에 구현체를 연결 |
| 모듈 형태 | object 또는 class | abstract class 또는 interface |
| 함수 본문 | 있음 | 없음(추상 함수) |
| 대표 사례 | 외부 라이브러리 객체, Builder 사용 | Repository, DataSource 인터페이스 |

## 스코프: 객체의 생존 범위

기본적으로 Hilt는 주입을 요청할 때마다 새 인스턴스를 만듭니다. 같은 인스턴스를 재사용하려면 스코프 어노테이션을 붙입니다. 스코프는 Hilt 컴포넌트의 생명주기와 연결됩니다.

| 컴포넌트 | 스코프 어노테이션 | 생존 범위 |
|---|---|---|
| SingletonComponent | @Singleton | 앱 프로세스 전체 |
| ActivityRetainedComponent | @ActivityRetainedScoped | 구성 변경(화면 회전 등)을 넘어 유지 |
| ViewModelComponent | @ViewModelScoped | ViewModel 하나의 생명주기 |
| ActivityComponent | @ActivityScoped | Activity 하나의 생명주기 |

스코프를 붙인 객체는 해당 범위가 유지되는 동안 메모리에 남습니다. 꼭 공유해야 하는 객체에만 쓰는 편이 좋습니다. `@InstallIn`에 지정한 컴포넌트와 스코프 어노테이션이 서로 맞아야 한다는 점도 기억해야 합니다.

## ViewModel에 주입하기

ViewModel은 `@HiltViewModel`을 붙이고 생성자 주입을 사용합니다.

```kotlin
@HiltViewModel
class UserViewModel @Inject constructor(
    private val repository: UserRepository
) : ViewModel()
```

Activity나 Fragment에서는 `@AndroidEntryPoint`를 붙인 뒤 `by viewModels()`로 가져옵니다.

```kotlin
@AndroidEntryPoint
class UserActivity : AppCompatActivity() {
    private val viewModel: UserViewModel by viewModels()
}
```

Compose에서 쓰는 방법은 별도의 Hilt Compose 연동 라이브러리가 필요하고 패키지 구성이 바뀐 적이 있으므로, 사용 중인 버전의 공식 문서를 확인하시기 바랍니다.

## 정리

- Hilt는 객체를 만들어 전달하는 코드를 컴파일 시점에 생성해 주는 Android용 DI 라이브러리입니다.
- `@HiltAndroidApp`으로 시작하고, Android 클래스에는 `@AndroidEntryPoint`를 붙입니다.
- 직접 만든 클래스는 `@Inject constructor`, 인터페이스나 외부 클래스는 `@Module`의 `@Binds` 또는 `@Provides`로 만드는 방법을 알려 줍니다.
- 같은 인스턴스를 공유해야 할 때만 스코프를 붙이고, `@InstallIn`의 컴포넌트와 맞춥니다.
- ViewModel은 `@HiltViewModel`과 생성자 주입으로 의존성을 받습니다.
