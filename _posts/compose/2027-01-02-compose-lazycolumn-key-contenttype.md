---
layout: post
title: Compose LazyColumn 성능 팁 — key와 contentType
description: "LazyColumn의 items에 key와 contentType을 지정하는 이유와 방법, 그리고 리스트 성능을 위해 함께 점검할 항목을 정리합니다."
modified: 2027-01-02
tags: [Compose, LazyColumn, key, contentType]
categories: [개발, Compose]
permalink: "/compose/compose-lazycolumn-key-contenttype/"
---

목록 화면은 대부분 `LazyColumn`으로 만듭니다. 기본 사용법만으로도 동작하지만, 항목이 추가·삭제·이동되는 리스트에서는 `key`와 `contentType`을 지정했는지에 따라 상태 유지와 성능이 달라집니다. 이 글에서는 두 파라미터가 각각 무엇을 위한 것인지, 어떻게 쓰는지 정리합니다.

성능은 기기와 항목 구성에 따라 달라지므로 수치는 다루지 않습니다. 실제 효과는 직접 프로파일링해서 확인하시기 바랍니다.

## LazyColumn은 어떻게 항목을 다루는가

`LazyColumn`은 화면에 보이는 항목만 컴포지션합니다. 스크롤로 화면 밖으로 나간 항목은 버려지고, 새로 보이는 항목이 컴포지션됩니다. 이때 Compose는 "이전 컴포지션의 어떤 항목이 지금의 어떤 항목인가"를 식별해야 합니다.

`key`를 주지 않으면 기본 식별자는 항목의 **위치(index)** 입니다. 리스트 끝에 항목을 추가하는 경우에는 문제가 없지만, 앞쪽에 삽입하거나 중간 항목을 삭제하면 위치가 모두 밀립니다. Compose 입장에서는 "같은 위치의 항목 내용이 바뀐 것"으로 보이므로 기존 항목의 상태가 다른 항목에 붙거나 불필요한 작업이 늘어날 수 있습니다.

## key: 항목의 정체성 지정

`items`에 `key` 람다를 넘기면 위치 대신 그 값으로 항목을 식별합니다.

```kotlin
data class Message(val id: Long, val text: String)

@Composable
fun MessageList(messages: List<Message>) {
    LazyColumn {
        items(
            items = messages,
            key = { message -> message.id }
        ) { message ->
            MessageRow(message)
        }
    }
}
```

key를 지정하면 다음과 같은 이점이 있습니다.

- 항목이 이동해도 `remember`나 `rememberSaveable`로 들고 있던 상태가 같은 항목을 따라갑니다.
- 스크롤 위치가 항목 기준으로 유지되어, 데이터가 갱신될 때 화면이 튀는 현상을 줄일 수 있습니다.
- `Modifier.animateItem()` 같은 항목 애니메이션이 이동·삭제를 올바르게 인식합니다. 이 Modifier의 이름은 Compose 버전에 따라 다를 수 있으니 사용 중인 버전의 문서를 확인하시기 바랍니다.

### key 선택 시 주의점

- **고유해야 합니다.** 같은 key가 두 번 나오면 런타임에 예외가 발생할 수 있습니다. 서버 ID나 DB의 기본키처럼 안정적으로 유일한 값을 씁니다.
- **변하지 않아야 합니다.** 항목 내용이 바뀔 때 같이 바뀌는 값(예: 제목 문자열)은 key로 적합하지 않습니다.
- **Bundle에 저장 가능한 타입이어야 합니다.** key는 화면 회전 등에서 스크롤 위치 복원에 쓰이므로 Int, Long, String 같은 기본 타입을 쓰는 것이 안전합니다.

## contentType: 재사용 가능한 항목 구분

`LazyColumn`은 화면 밖으로 나간 항목의 컴포지션을 재사용할 수 있습니다. 이때 서로 구조가 다른 항목끼리 재사용하면 효율이 떨어집니다. `contentType`은 "이 항목은 어떤 종류의 레이아웃인가"를 알려 주어, 같은 종류끼리만 재사용되도록 돕습니다.

헤더, 일반 항목, 광고 배너처럼 종류가 섞인 리스트에서 특히 의미가 있습니다.

```kotlin
sealed interface FeedItem {
    val id: String
    data class Header(override val id: String, val title: String) : FeedItem
    data class Post(override val id: String, val body: String) : FeedItem
}

@Composable
fun Feed(items: List<FeedItem>) {
    LazyColumn {
        items(
            items = items,
            key = { it.id },
            contentType = { item ->
                when (item) {
                    is FeedItem.Header -> "header"
                    is FeedItem.Post -> "post"
                }
            }
        ) { item ->
            when (item) {
                is FeedItem.Header -> HeaderRow(item.title)
                is FeedItem.Post -> PostRow(item.body)
            }
        }
    }
}
```

모든 항목이 같은 종류라면 `contentType`은 생략해도 됩니다. 종류가 두 가지 이상 섞여 있을 때 지정하면 됩니다.

## key와 contentType 비교

| 구분 | key | contentType |
|---|---|---|
| 목적 | 항목 하나하나의 정체성 식별 | 레이아웃 종류 구분 |
| 값의 성격 | 항목마다 고유 | 같은 종류면 같은 값 |
| 효과 | 상태·스크롤·애니메이션이 항목을 따라감 | 같은 종류끼리 컴포지션 재사용 |
| 생략 시 | 위치(index)로 식별 | 모두 같은 종류로 취급 |

## 함께 점검할 항목

key와 contentType 외에도 리스트 성능에 영향을 주는 요소가 있습니다.

- **항목 Composable의 파라미터를 안정적으로 유지합니다.** 매번 새 객체나 불안정한 타입을 넘기면 불필요한 리컴포지션이 생길 수 있습니다. 리컴포지션 원인은 Layout Inspector의 리컴포지션 카운트로 확인할 수 있습니다.
- **항목 안에서 무거운 계산을 하지 않습니다.** 정렬이나 필터링은 ViewModel 등에서 미리 하고, Composable에서는 결과만 그립니다.
- **`LazyColumn` 안에 스크롤 가능한 `Column`을 중첩하지 않습니다.** 같은 방향의 스크롤 중첩은 제약 조건 문제로 예외가 나거나 lazy 동작이 무력화됩니다.
- **릴리스 빌드로 측정합니다.** 디버그 빌드는 실제보다 느리게 보일 수 있습니다.

## 정리

- `key`는 항목의 정체성을 지정합니다. 항목이 추가·삭제·이동되는 리스트라면 안정적이고 고유한 ID를 key로 지정하는 것이 좋습니다.
- `contentType`은 레이아웃 종류를 구분해 컴포지션 재사용 효율을 높입니다. 종류가 섞인 리스트에서 지정합니다.
- 두 값 모두 적용 전후를 직접 측정해 효과를 확인하는 것이 가장 확실합니다.
