# R5. 화장대 등록

내 화장대를 촬영해 제품을 인식하고, 검색으로 더하거나 빼서 내가 가진 화장품 목록을 만드는 흐름입니다.

## 언제

FAB 촬영 메뉴에서 "화장대"를 골랐을 때, 기록 화면에서 제품을 추가할 때.

## 흐름

| 단계 | 화면 |
|---|---|
| 1 | AI 사진 촬영 (화장대 인식) |
| 2 | 기록 화면 위 [Dialog](../components/dialog.md) "화장대 제품 등록" (인식된 제품 + 검색으로 추가) |
| 3 | "등록완료" → 기록 화면 "내가 보유한 제품"에 반영 |

## 조립 순서

### 1. AI 사진 촬영

| 순서 | 부품 | 종류 · 값 |
|---|---|---|
| 1 | [Header](../components/header.md) | `modal` + `inverse`, 타이틀 "AI 사진 촬영" + 닫기 |
| 2 | 촬영 가이드 문구 | [R2](r2-skin-diagnosis.md#레시피-안-요소)와 같은 띠. 예: "화장품이 잘 보이도록 테두리에 맞춰 찍어주세요" |
| 3 | 카메라 화면 + 모서리 가이드 | 흰 모서리 선 4개 |
| 고정 | [Shutter](../components/shutter.md) | 하단 가운데, 왼쪽에 앨범 썸네일 |

### 2. 화장대 제품 등록 (Dialog)

| 순서 | 부품 | 종류 · 값 | 아래 간격 |
|---|---|---|---|
| 1 | [Header](../components/header.md) | `modal` "화장대 제품 등록" | `spacing/4` |
| 2 | [Search Field](../components/search-field.md) | `md` "제품명이나 브랜드로 검색" | `spacing/4` |
| 3 | 구역 제목 줄 | "등록된 제품" + [Button](../components/button.md) `ghost` `sm` "제품촬영" | `spacing/3` |
| 4 | [Product Card](../components/product-card.md) 목록 | `list`, 편집 목록 틀(구분선), 삭제 액션 | `spacing/4` |
| 5 | 하단 CTA | Button `default` `lg` "등록완료" | |

## 빈칸

| 빈칸 | 예 |
|---|---|
| 가이드 문구 | "화장품이 잘 보이도록 테두리에 맞춰 찍어주세요" |
| 인식된 제품 | 브랜드, 제품명, 태그 최대 2개 |

## 화면 상태

| 상태 | 모양 |
|---|---|
| 인식 중 | 촬영 후 Dialog 목록 자리에 `accent` 블록 |
| 인식된 제품이 없을 때 | "제품을 찾지 못했어요" + "검색하거나 다시 촬영해 보세요" + Button `ghost` "다시 촬영하기" |
| 등록된 제품이 없을 때 | "아직 등록된 제품이 없어요" + "제품촬영" 안내 |
| 등록한 내용이 있는데 닫을 때 | Dialog `alert` "등록하지 않고 나갈까요?" |
| 삭제 | 삭제 X를 누르면 바로 목록에서 빠진다 (등록완료 전이라 확인 없음) |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 촬영 화면은 검정 배경 + `inverse` 헤더 | 🔒 고정 | 완성본 |
| 등록은 Dialog (편집 목록) | 🔒 고정 | 결정 (Bottom Sheet · Dialog 구분) |
| 편집 목록은 구분선 + 삭제 X | 🔒 고정 | 결정 (카드 틀) |
| 태그 최대 2개 | 🔒 고정 | 결정 (Badge) |
| 등록완료 전 삭제는 확인 없이 | 🔓 열림 | 대비. 등록된 뒤 기록 화면에서의 삭제는 `alert` 확인 |

## 뼈대 코드

```tsx
<Dialog title="화장대 제품 등록" open={open} onOpenChange={guardClose}
  footer={<Button>등록완료</Button>}>
  <SearchField placeholder="제품명이나 브랜드로 검색" />
  <SectionHeader title="등록된 제품" action={<Button variant="ghost" size="sm">제품촬영</Button>} />
  <ProductList variant="list" frame="divided" action="remove" items={detected} />
</Dialog>
```
