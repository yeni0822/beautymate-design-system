# Bottom Sheet

화면 아래에서 올라오는 판입니다. 긴 목록에서 무언가를 **고르는** 작업에 씁니다. 비교할 제품 선택처럼 화면 대부분을 쓰는 작업입니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 긴 목록에서 고를 때는 Bottom Sheet, 짧게 편집·확인할 때는 [Dialog](dialog.md)
- 위쪽에 핸들 + 왼쪽 제목. 닫기 버튼은 두지 않는다
- 제목과 하단 CTA는 고정, 가운데만 스크롤
- 열리면 뒤 화면을 어둡게 하고, 하단 탭과 FAB을 숨긴다

## 베이스

```bash
npx shadcn@latest add drawer
```

---

## Bottom Sheet · Dialog 구분

| 언제 | 부품 |
|---|---|
| 긴 목록에서 고르는 작업, 화면 대부분을 쓴다 | **Bottom Sheet** |
| 지금 화면 위에서 짧게 편집·등록하고 돌아온다 | [Dialog](dialog.md) |
| "삭제할까요?" 같은 확인 | [Dialog](dialog.md) `alert` |

## 모양

| 요소 | 값 |
|---|---|
| 판 | `background`, 위쪽 `rounded-t-3xl` (24), `shadow/lg` |
| 핸들 | 50 × 6, `accent`, `rounded-full`, 위 여백 `spacing/3` (12) |
| 제목 | 왼쪽 정렬 `title/md-semibold`, 좌우 `spacing/4` |
| 제목 → 내용 | `spacing/4` |
| 내용 | 좌우 `spacing/4`. 보통 [Search Field](search-field.md) → [Chip](chip.md) → [Product Card](product-card.md) 고르는 목록 |
| 하단 | [Button](button.md)의 하단 고정 CTA 영역 |
| 높이 | 내용만큼, 최대 화면의 90% |
| 뒤 화면 | `foreground` 40% |

## 상황

### 상태

| 상태 | 모양 | 근거 |
|---|---|---|
| 열림 | 아래에서 올라온다 | 완성본 |
| 닫힘 | 아래로 내려간다 | 대비 |
| CTA 비활성 | 고른 개수가 모자라면 CTA 비활성 + 진행 상태 ("비교하기(1/2)") | 완성본 |

### 내용

| 상황 | 규칙 |
|---|---|
| 내용이 길 때 | 핸들·제목·CTA는 고정, 가운데만 스크롤 |
| 내용이 비었을 때 | 검색 결과 없음 안내 ([Search Field](search-field.md) 규칙) |
| 키보드가 올라올 때 | 시트가 키보드 위로 올라간다 |

### 닫기

| 방법 | 동작 |
|---|---|
| 아래로 쓸기 | 닫힌다 |
| 바깥(어두운 영역) 누르기 | 닫힌다 |
| 기기 뒤로가기 | 닫힌다 |
| 고르던 중 | 확인 없이 바로 닫는다 (다시 고르면 된다) |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 고르는 작업에만 쓴다. 편집·확인은 Dialog | 🔒 고정 | 결정 |
| 핸들 + 왼쪽 제목, 닫기 버튼 없음 | 🔒 고정 | 완성본 제품비교 선택 시트 |
| 위쪽 `rounded-t-3xl` + `shadow/lg` | 🔒 고정 | 컴포넌트 페이지 `BottomSheet` |
| 제목·CTA 고정, 가운데 스크롤 | 🔒 고정 | 대비 |
| 열리면 하단 탭·FAB 숨김 | 🔒 고정 | 결정 |
| 최대 높이 90% | 🔓 열림 | 대비. 내용이 적으면 낮게 |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `open` / `onOpenChange` | boolean / function | `false` | 열림 |
| `title` | string | 필수 | 왼쪽 제목 |
| `footer` | ReactNode | 없음 | 하단 고정 CTA |

```tsx
<BottomSheet open={open} onOpenChange={setOpen} title="제품을 선택해주세요"
  footer={<Button disabled={picked.length < 2}>비교하기({picked.length}/2)</Button>}>
  <SearchField placeholder="제품명이나 브랜드로 검색" />
  …
</BottomSheet>
```

## 토큰

`background` · `accent` · `foreground` · `shadow/lg` · `radius/3xl` · `radius/full` · `spacing/3` · `spacing/4` · `title/md-semibold`

## 접근성

- shadcn Drawer가 `role="dialog"`와 초점 가두기를 처리한다
- 제목을 시트의 접근성 이름으로 연결한다 (`aria-labelledby`)
- 닫기 버튼이 없으므로 Esc·뒤로가기로 닫히게 한다

## 같이 쓰는 부품

- [Search Field](search-field.md) · [Chip](chip.md) · [Product Card](product-card.md) (고르는 목록) · [Button](button.md) (하단 CTA)

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 짧은 확인을 시트로 | Dialog `alert` |
| 시트 위에 닫기 X | 핸들, 아래로 쓸기 |
| CTA까지 함께 스크롤 | CTA 고정 |
| 시트 위에 하단 탭·FAB | 숨긴다 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 핸들 위 여백 14 | 12 |
| 그림자 오른쪽 2 | 위쪽 2 (`shadow/lg`) |
| 제목 "제품을 선택해주세요." | 마침표 없음 (제목 규칙) |

## 출처

Figma 컴포넌트 페이지: `BottomSheet`
완성본: 제품비교 (선택 시트)
