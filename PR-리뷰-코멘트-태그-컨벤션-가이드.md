# PR 리뷰 코멘트 태그 컨벤션 가이드

## 개요

PR 리뷰 시 코멘트 앞에 **태그(라벨)** 를 붙여 의도를 명확히 전달하는 방식이다.
[Conventional Comments](https://conventionalcomments.org/) 표준을 기반으로 하며, 팀 상황에 맞게 변형하여 사용할 수 있다.

## 코멘트 형식

```
<label> [(decoration)]: <subject>

[discussion]
```

- **label** (필수): 코멘트의 종류
- **decoration** (선택): 부가 정보 (blocking, non-blocking, if-minor 등)
- **subject** (필수): 핵심 내용 요약
- **discussion** (선택): 배경, 이유, 다음 단계 등 보충 설명

## 주요 태그 (Labels)

### `praise` — 칭찬
좋은 코드나 개선된 부분을 인정할 때 사용한다.

> **praise:** 이 부분 헬퍼 함수로 분리한 거 깔끔하네요!

### `suggestion` — 제안
개선 아이디어나 더 나은 패턴을 제안할 때 사용한다.

> **suggestion (non-blocking):** `Optional`을 사용하면 null 체크를 줄일 수 있을 것 같습니다.

### `issue` — 문제점
버그, 논리 오류 등 반드시 수정이 필요한 문제를 지적할 때 사용한다.

> **issue (blocking):** 이 로직은 배열이 비어있을 때 `IndexOutOfBoundsException`이 발생합니다.

### `question` — 질문
코드의 의도나 맥락이 궁금할 때 사용한다.

> **question:** 여기서 캐시 TTL을 5분으로 설정한 이유가 있나요?

### `thought` — 생각/의견
깊이 고민할 필요까지는 없지만 공유하고 싶은 생각이 있을 때 사용한다.

> **thought:** 나중에 이 모듈을 분리하면 테스트가 더 수월해질 것 같습니다.

### `nitpick` — 사소한 지적
기능에는 영향이 없지만 스타일이나 컨벤션 차원에서 짚어주고 싶을 때 사용한다.

> **nitpick (non-blocking):** 변수명 `uc`보다 `userCount`가 더 명확할 것 같습니다.

### `todo` — 할 일
이 PR 또는 후속 작업에서 처리해야 할 사항을 남길 때 사용한다.

> **todo:** 이 엔드포인트에 대한 통합 테스트를 추가해주세요.

### `chore` — 잡일
리팩터링, 정리, 설정 변경 등 기능과 직접 관련 없는 작업을 요청할 때 사용한다.

> **chore:** 사용하지 않는 import 정리가 필요합니다.

### `note` — 참고
리뷰어가 참고 정보를 공유할 때 사용한다. 수정 요청은 아니다.

> **note:** 이 라이브러리는 다음 메이저 버전에서 deprecated될 예정입니다.

## 데코레이션 (Decorations)

태그 뒤에 괄호로 붙여 코멘트의 중요도와 맥락을 추가한다.

| 데코레이션 | 의미 |
|---|---|
| `blocking` | 이 코멘트가 해결되기 전까지 머지 불가 |
| `non-blocking` | 참고 사항이며 머지를 막지 않음 |
| `if-minor` | 수정이 간단하면 반영, 아니면 넘어가도 됨 |

커스텀 데코레이션도 가능하다: `security`, `performance`, `test`, `a11y` 등

### 예시

```
suggestion (blocking, security): 직접 DOM purify 함수를 구현하기보다
기존 라이브러리 사용을 권장합니다.
```

```
suggestion (non-blocking, test): 고양이가 완전히 사라지는 케이스에 대한
단위 테스트가 빠진 것 같습니다.
```

## PR 승인/반려 기준 — 리뷰어 (Reviewer)

- **Approve** — `praise`, `suggestion (non-blocking)`, `nitpick`, `thought`, `note`만 있는 경우
- **Comment** — `question`이 있거나 논의가 필요한 경우
- **Request Changes** — `issue (blocking)` 또는 `todo (blocking)`가 있는 경우

## PR 머지 기준 — 작성자 (Author)

리뷰를 받은 뒤 아래 기준으로 머지 가능 여부를 판단한다.

### ✅ 바로 머지 가능

다음 태그의 코멘트**만** 남아 있는 경우, 추가 리뷰 요청 없이 머지할 수 있다.

- `praise` — 대응 불필요
- `nitpick (non-blocking)` — 간단하면 반영, 아니면 스킵 가능
- `thought` — 읽고 참고만 하면 됨
- `note` — 정보 공유 목적이므로 대응 불필요
- `suggestion (non-blocking)` — 반영 여부는 작성자 재량

### ⏸️ 반영 후 머지 가능 (리리뷰 불필요)

코멘트를 반영한 뒤, 리뷰어에게 다시 리뷰를 요청하지 않고 셀프 머지할 수 있다.

- `suggestion (if-minor)` — 수정이 간단한 경우 반영 후 머지
- `chore` — import 정리, 오타 수정 등 단순 작업 반영 후 머지
- `todo (non-blocking)` — 후속 이슈로 등록하고 머지

### 🔁 반영 후 리리뷰 필요

반드시 수정 후 리뷰어에게 다시 리뷰를 요청해야 한다. **리리뷰 승인 전까지 머지 금지.**

- `issue (blocking)` — 버그, 논리 오류 등 반드시 수정 필요
- `suggestion (blocking)` — 리뷰어가 강하게 권장하는 변경
- `todo (blocking)` — 이 PR 안에서 반드시 처리해야 하는 작업
- `question` (미답변) — 리뷰어의 질문에 답변하거나 코드로 해소한 뒤 확인 필요

## 참고 자료

- [Conventional Comments 공식 사이트](https://conventionalcomments.org/)
- [Graphite — Conventional Comments 가이드](https://graphite.com/guides/conventional-comments)
