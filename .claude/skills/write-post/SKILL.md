---
name: write-post
description: 블로그(kimyounghoons.github.io, Jekyll Chirpy) 글 1편을 작성해 PR로 올린다. "글 써줘", "포스트 작성", 자동 글 작성 예약 실행 시 사용. 인자로 주제나 카테고리(stock/realestate/dev)를 줄 수 있고, 없으면 topics.md에서 다음 주제를 고른다.
---

# 블로그 글 1편 작성 → PR

## 1. 주제 고르기

- 인자로 주제가 주어지면 그 주제를 쓴다.
- 없으면 `.claude/skills/write-post/topics.md`를 연다.
  - 카테고리는 **stock → realestate → dev** 순서로 돌아가며 쓴다. 바로 직전에 쓴 카테고리는 topics.md 맨 아래 `## 기록`의 마지막 줄로 판단한다.
  - 고른 카테고리 섹션에서 **체크되지 않은 첫 번째 항목(`- [ ]`)**을 쓴다.
  - 그 카테고리에 남은 주제가 없으면 다음 카테고리로 넘어간다. 세 카테고리 모두 비었으면 기존 글과 겹치지 않는 새 주제를 5개씩 topics.md에 추가한 뒤 진행한다.
- `_posts/` 아래를 grep해 이미 같은 주제의 글이 있는지 확인한다. 있으면 그 항목에 체크하고 다음 항목으로 넘어간다.

## 2. 파일 위치와 이름

| 카테고리 | 폴더 | categories | permalink |
|---|---|---|---|
| stock | `_posts/stock/` | `[재테크, 주식]` | `/stock/<slug>/` |
| realestate | `_posts/realestate/` | `[재테크, 부동산]` | `/realestate/<slug>/` |
| dev (Android) | `_posts/android/` | `[개발, Android]` | `/android/<slug>/` |
| dev (Compose) | `_posts/compose/` | `[개발, Compose]` | `/compose/<slug>/` |
| dev (Kotlin) | `_posts/android/` | `[개발, Kotlin]` | `/kotlin/<slug>/` |

- 파일명: `YYYY-MM-DD-<slug>.md`. 날짜는 **한국 시간(Asia/Seoul) 기준 오늘**이다(`TZ=Asia/Seoul date +%F`).
- slug는 영문 소문자와 하이픈만 쓴다(예: `etf-basics`).

## 3. Front matter (기존 글과 똑같은 형식)

```yaml
---
layout: post
title: <제목>
description: "<검색 결과에 보일 1~2문장 요약>"
modified: <YYYY-MM-DD>
tags: [<태그 3~5개>]
categories: [<표 참고>]
permalink: "/<폴더>/<slug>/"
mermaid: true
---
```

- `mermaid: true`는 본문에 Mermaid 다이어그램이 있을 때 넣는다(5장 참고). 없으면 이 줄은 뺀다.

## 4. 본문 작성 규칙

**문체와 구성**
- 재테크 글은 기존 글처럼 `~다`체(평서문)로 쓴다. 개발 글은 `~습니다`체로 쓴다.
- 도입 1~2문단에서 이 글이 무엇을 정리하는지 밝힌다. `## 소제목` 3~6개로 본문을 나누고, `## 정리`로 끝낸다.
- 분량은 공백 포함 2,500~5,000자 정도로 쓴다. 비교할 내용이 있으면 표를 1개 이상 넣는다.
- 쓰기 전에 같은 카테고리의 최근 글 1~2편을 읽고 톤을 맞춘다.

**정확성 (가장 중요)**
- 세율, 한도, 금리, 기준금액처럼 **정책에 따라 바뀌는 숫자는 쓰지 않는다**. 구조와 개념을 설명하고, 확인할 곳(홈택스, 위택스, 금융감독원, 청약홈 등)을 안내한다. 기존 부동산 세금 글의 인용 박스(`> 아래 세율·기준금액은...`) 방식을 따른다.
- 특정 종목 추천, 매수·매도 권유, 수익 보장 표현은 쓰지 않는다.
- 확실하지 않은 사실은 쓰지 않는다. 지어낸 통계, 사례, 출처, 인용도 절대 넣지 않는다.
- 개발 글의 코드는 실제로 컴파일되는 형태로 쓰고, ```kotlin 같은 언어 표시를 붙인다. API가 deprecated되었는지 확인하고, 확실하지 않으면 그 API를 다루지 않는다.

**금지**
- 이미지 링크(`![](...)`)를 넣지 않는다(존재하지 않는 파일을 가리키게 됨). 그림이 필요하면 아래 Mermaid 다이어그램으로 그린다.
- AI가 작성했다는 메타 문구나 "이 글에서는 ~를 알아보겠습니다!" 같은 상투적 마무리를 쓰지 않는다.

## 5. 다이어그램 (Mermaid)

글만으로는 구조가 한눈에 안 들어오므로, **글마다 Mermaid 다이어그램을 1~2개** 넣는다. Chirpy 테마가 front matter의 `mermaid: true`를 보고 브라우저에서 그려 준다.

**어디에 넣나**
- 절차·흐름(청약 신청 순서, 매매 계약 과정, 주문 체결 흐름) → `flowchart LR` 또는 `flowchart TD`
- 개념 간 관계·분류(ETF 종류, 세금의 부과 단계, 아키텍처 계층) → `flowchart TD`
- 주체 간 주고받는 흐름(매수자·중개사·은행, Activity·ViewModel·Repository) → `sequenceDiagram`
- 상태 변화(Lifecycle, 주문 상태) → `stateDiagram-v2`
- 시간 순서(보유 기간별 단계) → `timeline`
- 다이어그램은 해당 설명 문단 바로 아래에 두고, 위나 아래에 무엇을 그린 것인지 한 문장으로 설명한다.

**작성 규칙**
- 코드 블록 언어는 반드시 `mermaid`로 쓴다.
  ````markdown
  ```mermaid
  flowchart LR
    A["청약통장 가입"] --> B["자격 요건 충족"] --> C["청약 신청"] --> D["당첨·계약"]
  ```
  ````
- 노드가 한글이거나 공백·괄호·쉼표·가운뎃점을 포함하면 라벨을 큰따옴표로 감싼다: `A["양도소득세 (보유 2년 이상)"]`.
- 노드 ID는 영문·숫자만 쓴다(`A`, `buyer`, `step1`). 한글을 ID로 쓰지 않는다.
- 한 다이어그램의 노드는 4~10개로 유지한다. 많아지면 두 개로 나눈다.
- 다이어그램 안에도 정책에 따라 바뀌는 숫자(세율·한도·금리·기준금액)를 쓰지 않는다. 본문과 같은 정확성 규칙을 따른다.
- 색·스타일 지정(`style`, `classDef`, `%%{init}%%`)은 쓰지 않는다. 테마 기본값(라이트·다크 모드 자동 대응)을 따른다.
- 모든 링크·화살표가 정의된 노드를 가리키는지, 괄호와 따옴표가 짝이 맞는지 다시 확인한다. 문법 오류가 있으면 그림 대신 오류 문구가 보인다.

## 6. 저장하고 PR 올리기

1. topics.md에서 쓴 항목을 `- [x]`로 바꾸고, 맨 아래 `## 기록`에 `- YYYY-MM-DD <카테고리> <slug>` 한 줄을 추가한다.
2. 브랜치를 만들고 커밋한 뒤 push한다.
   ```bash
   git checkout -b auto-post/<YYYY-MM-DD>-<slug>
   git add _posts .claude/skills/write-post/topics.md
   git commit -m "post: <제목>"
   git push -u origin HEAD
   ```
3. `gh pr create --base master --title "post: <제목>" --body "<요약 3줄 + 검수 포인트(정책 숫자·사실관계 확인 필요 부분, 다이어그램이 내용과 맞는지·미리보기에서 정상 렌더링되는지)>"`
4. **master에 직접 push하거나 PR을 머지하지 않는다.** 머지는 블로그 주인이 검수한 뒤 직접 한다.
