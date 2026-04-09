# PR 리뷰 코멘트 태그 컨벤션 가이드

## 개요

PR 리뷰 시 코멘트 앞에 **태그(라벨)** 를 붙여 의도를 명확히 전달하는 방식이다.
[Conventional Comments](https://conventionalcomments.org/) 표준을 기반으로 하되, 실용적으로 5개 태그만 사용한다.

## 코멘트 형식

```
<label> [(decoration)]: <subject>

[discussion]
```

- **label** (필수): 코멘트의 종류
- **decoration** (선택): 부가 정보 (blocking, non-blocking, if-minor 등)
- **subject** (필수): 핵심 내용 요약
- **discussion** (선택): 배경, 이유, 다음 단계 등 보충 설명

## 태그 (Labels)

### `issue` — 문제점
버그, 논리 오류, 보안 취약점 등 **반드시 수정이 필요한** 문제를 지적할 때 사용한다.

> **issue (blocking):** 배열이 비어있을 때 `IndexOutOfBoundsException`이 발생합니다.

### `suggestion` — 제안
더 나은 방법이나 개선 아이디어를 제안할 때 사용한다. 기존 `todo`, `chore`도 이 태그로 통합한다.

> **suggestion (non-blocking):** `Optional`을 사용하면 null 체크를 줄일 수 있을 것 같습니다.

> **suggestion (blocking):** 직접 DOM purify 함수를 구현하기보다 기존 라이브러리 사용을 권장합니다.

### `question` — 질문
코드의 의도나 맥락이 궁금할 때 사용한다.

> **question:** 여기서 캐시 TTL을 5분으로 설정한 이유가 있나요?

### `nitpick` — 사소한 지적
기능에는 영향 없지만 스타일, 네이밍, 컨벤션 차원에서 짚어줄 때 사용한다. 항상 non-blocking이다.

> **nitpick:** 변수명 `uc`보다 `userCount`가 더 명확할 것 같습니다.

### `praise` — 칭찬
좋은 코드나 개선된 부분을 인정할 때 사용한다.

> **praise:** 이 부분 헬퍼 함수로 분리한 거 깔끔하네요!

## 데코레이션 (Decorations)

태그 뒤에 괄호로 붙여 코멘트의 중요도와 맥락을 추가한다.

| 데코레이션 | 의미 |
|---|---|
| `blocking` | 이 코멘트가 해결되기 전까지 머지 불가 |
| `non-blocking` | 참고 사항이며 머지를 막지 않음 |
| `if-minor` | 수정이 간단하면 반영, 아니면 넘어가도 됨 |

커스텀 데코레이션도 가능하다: `security`, `performance`, `test` 등

## PR 승인/반려 기준 — 리뷰어 (Reviewer)

- **Approve** — `praise`, `suggestion (non-blocking)`, `nitpick`만 있는 경우
- **Comment** — `question`이 있거나 논의가 필요한 경우
- **Request Changes** — `issue (blocking)` 또는 `suggestion (blocking)`가 있는 경우

## PR 머지 기준 — 작성자 (Author)

리뷰를 받은 뒤 아래 기준으로 머지 가능 여부를 판단한다.

### ✅ 바로 머지 가능

다음 태그의 코멘트**만** 남아 있는 경우, 추가 리뷰 요청 없이 머지할 수 있다.

- `praise` — 대응 불필요
- `nitpick` — 간단하면 반영, 아니면 스킵 가능
- `suggestion (non-blocking)` — 반영 여부는 작성자 재량

### ⏸️ 반영 후 머지 가능 (리리뷰 불필요)

코멘트를 반영한 뒤, 리뷰어에게 다시 리뷰를 요청하지 않고 셀프 머지할 수 있다.

- `suggestion (if-minor)` — 수정이 간단한 경우 반영 후 머지

### 🔁 반영 후 리리뷰 필요

반드시 수정 후 리뷰어에게 다시 리뷰를 요청해야 한다. **리리뷰 승인 전까지 머지 금지.**

- `issue (blocking)` — 버그, 논리 오류 등 반드시 수정 필요
- `suggestion (blocking)` — 리뷰어가 강하게 권장하는 변경
- `question` (미답변) — 리뷰어의 질문에 답변하거나 코드로 해소한 뒤 확인 필요

## 참고 자료

- [Conventional Comments 공식 사이트](https://conventionalcomments.org/)
- [Graphite — Conventional Comments 가이드](https://graphite.com/guides/conventional-comments)
