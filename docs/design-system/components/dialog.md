# Dialog

화면 가운데 뜨는 팝업입니다. 지금 화면 위에서 **짧게 편집·등록**하고 돌아오거나, 되돌리기 어려운 행동을 **확인**할 때 씁니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 편집·등록은 `default`, 확인은 `alert`
- 긴 목록에서 고를 때는 [Bottom Sheet](bottom-sheet.md)
- 위쪽은 [Header](header.md) `modal` (가운데 제목 + 닫기)
- 열리면 뒤 화면을 어둡게 하고, 하단 탭과 FAB을 숨긴다

## 베이스

```bash
npx shadcn@latest add dialog alert-dialog
```

---

## 종류 (variant)

| variant | 언제 | 사용처 |
|---|---|---|
| `default` | 짧은 편집·등록 | 화장대 제품 등록 |
| `alert` | 확인 ("삭제할까요?", "등록하지 않고 나갈까요?") | 대비 |

## 모양

### 공통

| 요소 | 값 |
|---|---|
| 판 | `background`, `rounded-xl` (12), 그림자 없음 |
| 폭 | 화면 − 32 (343) |
| 안쪽 | `spacing/4` (16) |
| 뒤 화면 | `foreground` 40% |
| 높이 | 내용만큼, 최대 화면의 80% |

### `default`

| 요소 | 값 |
|---|---|
| 위쪽 | [Header](header.md) `modal` |
| 내용 | 보통 [Search Field](search-field.md) → 구역 제목 줄 → [Product Card](product-card.md) 편집 목록 |
| 구역 제목 줄 | 제목 `body/lg-medium` 왼쪽 + 오른쪽 [Button](button.md) `ghost` `sm` (예: "제품촬영") |
| 하단 | [Button](button.md) `default` `lg`, 폭 채움, 위 `spacing/4` |

### `alert`

| 요소 | 값 |
|---|---|
| 제목 | `title/md-semibold`, 가운데 |
| 설명 | `body/md-regular` · `muted-foreground`, 가운데, 제목 아래 `spacing/2` |
| 버튼 | [`ghost` `md` 취소] [`default` `md` 확인] 가로로 나란히, 사이 `spacing/2`, 설명 아래 `spacing/6` |

## 상황

### 상태

| 상태 | 모양 | 근거 |
|---|---|---|
| 열림 | 가운데 나타난다 | 완성본 |
| 닫힘 | 사라진다 | 대비 |

### 내용

| 상황 | 규칙 |
|---|---|
| 내용이 길 때 | 헤더·CTA 고정, 가운데만 스크롤 (최대 80%) |
| 목록이 비었을 때 | "아직 등록된 제품이 없어요" + "제품촬영" 안내 |
| 키보드가 올라올 때 | 팝업이 위로 밀려 올라간다 |
| `alert` 문구 | 제목은 질문으로 ("삭제할까요?"), 설명은 결과를 알려준다 ("삭제한 제품은 되돌릴 수 없어요") |

### 닫기

| 방법 | 동작 |
|---|---|
| 닫기 X | 닫힌다 |
| 바깥(어두운 영역) 누르기 | 닫힌다. `alert`는 닫히지 않는다 (반드시 버튼으로 답한다) |
| 기기 뒤로가기 | 닫힌다 |
| 등록한 내용이 있을 때 닫으려 하면 | `alert` "등록하지 않고 나갈까요?"로 한 번 확인 |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 편집·등록·확인에만 쓴다. 고르기는 Bottom Sheet | 🔒 고정 | 결정 |
| 위쪽은 Header `modal` | 🔒 고정 | 컴포넌트 페이지 `popup header` |
| 폭 343, `rounded-xl`, 그림자 없음 | 🔒 고정 | 결정 (완성본 339 → 343) |
| `alert`는 바깥 누르기로 닫히지 않는다 | 🔒 고정 | 대비 |
| 등록한 내용이 있으면 나가기 전 확인 | 🔒 고정 | 대비 |
| `alert` 버튼 문구 | 🔓 열림 | 대비. 행동을 그대로 쓴다 ("삭제하기", "나가기") |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `variant` | `default` · `alert` | `default` | 종류 |
| `open` / `onOpenChange` | boolean / function | `false` | 열림 |
| `title` | string | 필수 | 제목 |
| `description` | string | — | `alert` 설명 |
| `confirmLabel` / `onConfirm` | string / function | — | `alert` 확인 버튼 |
| `footer` | ReactNode | — | `default` 하단 CTA |

```tsx
<Dialog title="화장대 제품 등록" open={open} onOpenChange={setOpen}
  footer={<Button>등록완료</Button>}>…</Dialog>

<Dialog variant="alert" title="삭제할까요?" description="삭제한 제품은 되돌릴 수 없어요"
  confirmLabel="삭제하기" onConfirm={remove} />
```

## 토큰

`background` · `foreground` · `muted-foreground` · `radius/xl` · `spacing/2` · `spacing/4` · `spacing/6` · `title/md-semibold` · `body/lg-medium` · `body/md-regular`

## 접근성

- `default`는 `role="dialog"`, `alert`는 `role="alertdialog"` (shadcn이 처리)
- 열리면 초점이 팝업 안으로 들어가고, 닫히면 연 버튼으로 돌아간다
- 제목을 접근성 이름으로 연결한다

## 같이 쓰는 부품

- [Header](header.md) `modal` · [Search Field](search-field.md) · [Product Card](product-card.md) 편집 목록 · [Button](button.md)

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 긴 목록 고르기를 팝업으로 | Bottom Sheet |
| `alert`를 바깥 누르기로 닫기 | 버튼으로 답하게 |
| 팝업 폭을 화면마다 다르게 | 343 |
| 팝업에 그림자 | 뒤 화면 어둡게 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 폭 339 (양옆 18) | 343 (양옆 16) |
| 검색창 40, `muted` 면 | Search Field `md` 44, `accent` |
| CTA 45 | 48 |
| 삭제 X 16 | `icon/size-6`, 누르는 영역 44 (Product Card 액션 규칙) |
| 행 구분선 `bg/emphasis` | `border-subtle` (같은 값) |

## 출처

Figma 컴포넌트 페이지: `popup header`, `CTA Button M`
완성본: 화장대 제품추가
