# Selection Button

설문에서 답을 고르는 카드형 선택지입니다. 피부 상태 자가 평가처럼 질문 하나에 보기 여러 개 중 하나를 고를 때 씁니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 회색 면(`accent`) 위에 보기 글자. 고르면 `primary` 테두리 + 세이지 글자
- 하나를 고르면 나머지는 연회색으로 물러난다
- 기본은 하나만 선택. 다음 질문으로는 하단 "다음으로" 버튼으로 넘어간다
- 라디오 동그라미는 쓰지 않는다

## 베이스

```bash
npx shadcn@latest add radio-group
```

`beauty/selection-button` — RadioGroup의 동작에 카드 모양을 입힙니다.

---

## 모양

| 요소 | 값 |
|---|---|
| 높이 | 52 (글자 행간 24 + 위아래 14) |
| 면 | `accent` |
| 모서리 | `rounded-xl` (12) |
| 좌우 안쪽 | `spacing/6` (24) |
| 글자 | `body/lg-medium` (16), 왼쪽 정렬 |
| 선택지 사이 | `spacing/2-5` (10) |
| 폭 | 화면 여백 안 전체 (343) |

## 상황

### 상태

| 상태 | 면 | 테두리 | 글자 | 근거 |
|---|---|---|---|---|
| 기본 (아직 안 고름) | `accent` | 없음 | `foreground` | 컴포넌트 페이지 State=Default |
| 선택됨 | `accent` | 1px `primary` (안쪽) | `primary-text` | 컴포넌트 페이지 State=Select |
| 미선택 (다른 보기를 고른 뒤) | `accent` | 없음 | `tertiary` | 컴포넌트 페이지 State=State3 · 결정 (Color C-2) |
| 눌림 | `border` (한 단계 진한 회색) | — | 그대로 | 대비 |
| 비활성 | `accent` | 없음 | `disabled` | 대비 |

미선택 보기도 누르면 바로 선택으로 바뀝니다.

### 내용

| 상황 | 규칙 |
|---|---|
| 글자가 길 때 | 2줄까지 줄바꿈, 높이가 늘어난다. 넘으면 문구를 줄인다 |
| 보기 개수 | 2~5개 |
| 여러 개 선택 | 같은 모양으로 여러 개 선택. 질문 아래에 "여러 개 고를 수 있어요" 안내 (대비) |

### 놓이는 곳

| 상황 | 규칙 |
|---|---|
| 질문 묶음 | 질문 번호 `title/xl-semibold` · `muted-foreground` → 질문 `title/lg-medium` → 보기 목록 (질문 → 보기 `spacing/4`) |
| 질문 사이 | `spacing/8` (32) |
| 화면 아래 | 하단 고정 CTA "다음으로". 질문에 답하기 전에는 비활성 |
| 화면 조립 | 레시피 "피부 진단 흐름" |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 선택됨은 1px `primary` 테두리 + `primary-text` 글자 | 🔒 고정 | 컴포넌트 페이지 · 결정 |
| 미선택은 `tertiary` 글자 | 🔒 고정 | 결정 (Color C-2) |
| 기본은 하나만 선택 | 🔒 고정 | 완성본 |
| 고른 뒤 자동으로 넘어가지 않는다 | 🔒 고정 | 완성본 "다음으로" 버튼 |
| 라디오 동그라미를 쓰지 않는다 | 🔒 고정 | 결정 |
| 여러 개 선택 | 🔓 열림 | 대비. 필요한 질문에서만 |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `type` (묶음) | `single` · `multiple` | `single` | 하나만 / 여러 개 |
| `value` / `onValueChange` (묶음) | string · string[] | — | 고른 보기 |
| `value` (보기) | string | 필수 | 보기 값 |
| `disabled` (보기) | boolean | `false` | 비활성 |
| children (보기) | string | 필수 | 보기 글자이자 접근성 이름 |

```tsx
<SelectionGroup value={answer} onValueChange={setAnswer}>
  <SelectionButton value="dry">건조하고 푸석하다</SelectionButton>
  <SelectionButton value="smooth">변함없이 매끈하다</SelectionButton>
  <SelectionButton value="tzone">일부 번들거린다(T존)</SelectionButton>
</SelectionGroup>
```

## 토큰

`accent` · `primary` · `primary-text` · `foreground` · `tertiary` · `border` · `disabled` · `muted-foreground` · `radius/xl` · `spacing/6` · `spacing/2-5` · `spacing/4` · `spacing/8` · `body/lg-medium` · `title/xl-semibold` · `title/lg-medium`

## 접근성

- 묶음은 `role="radiogroup"`(여러 개면 `group` + 체크박스), 질문 글자를 접근성 이름으로 연결
- 보기마다 `aria-checked`
- 키보드 위아래 화살표로 보기를 옮긴다 (RadioGroup 기본)

## 같이 쓰는 부품

- [Button](button.md): 하단 "다음으로"
- [Header](header.md) `back`: 설문 화면 위쪽

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 고르면 자동으로 다음 질문 | "다음으로" 버튼 |
| 라디오 동그라미 추가 | 테두리와 글자색으로 표시 |
| 선택됨을 면 색만 바꿔 표시 (회색 차이) | `primary` 테두리 |
| 15px 글자 | 16 (`body/lg-medium`) |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 높이 50 · 52 혼용 | 52 |
| 글자 15 | 16 |
| 모서리 10 | 12 |
| 숨겨진 라디오 버튼 레이어 | 삭제 |
| 이전 최종본의 선택됨 = 회색 면 차이만 | `primary` 테두리 |

## 출처

Figma 컴포넌트 페이지: `Selection button` (State = Default · Select · State3)
완성본: 피부진단하기 기본정보 및 설문
