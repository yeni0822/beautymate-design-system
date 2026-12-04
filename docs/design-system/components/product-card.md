# Product Card

서비스의 핵심 단위입니다. 제품 하나의 태그, 브랜드, 제품명, 별점 또는 가격을 보여줍니다. 목록을 훑어볼 때, 비교할 제품을 고를 때, 두 제품을 나란히 비교할 때 씁니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 카드 틀은 **카드가 하는 일**에 따라 고른다 (훑어보기 · 고르기 · 비교 · 사진 위 · 편집)
- 정보 순서는 모든 종류가 같다: 태그 → 브랜드 + 제품명 → 별점 또는 가격
- 태그는 최대 2개
- 액션 아이콘은 카드당 1개, 오른쪽 위
- 카드 전체를 누르면 상세로 간다

## 베이스

```bash
npx shadcn@latest add card
```

`beauty/product-card` — shadcn Card를 조합합니다. 틀은 아래 상황표에 따라 켜고 끕니다.

---

## 종류 (variant)

| variant | 배치 | 사용처 |
|---|---|---|
| `list` | 가로형. 썸네일 70 왼쪽 + 정보 오른쪽, 폭 343 | 홈 뷰티트렌드, 진단 결과 추천 제품, 비교 선택 시트, 화장대 등록 팝업 |
| `compact` | 세로형. 썸네일 100 위 + 정보 아래, 폭 100 | AI추천, 기록 |
| `compare` | 세로형 2단 (폭 165.5, 사이 12). 썸네일 + 정보 + 구매하기 | 비교 결과 |
| `featured` | 가로형. 썸네일 72 + 정보, 사진 위 흰 면 카드 | AI추천 상단 사진 위 |

`list`는 정보 줄을 **별점** 또는 **가격** 중 하나로 고릅니다 (`info="rating" | "price"`).

## 카드 틀 (상황별)

| 상황 | 틀 | variant |
|---|---|---|
| 훑어보는 목록 | **없음.** 썸네일 `accent` 면 + 항목 사이 여백 16 | `list`, `compact` |
| 고르는 목록 | `border-subtle` 1px · `rounded-lg` → 선택되면 `primary` 1px | `list` |
| 나란히 비교 | `shadow/sm` · `rounded-lg` | `compare` |
| 사진 위 | `background` 90% 면 · `rounded-xl` · 안쪽 `spacing/4` | `featured` |
| 편집 목록 | 없음 + 행 사이 `border-subtle` 구분선 | `list` |

자세한 이유는 [Radius · Shadow의 카드 틀](../foundations/radius-shadow.md#카드-틀).

## 해부도

### 공통 요소

| 요소 | 토큰 |
|---|---|
| 썸네일 | `accent` 면 · `rounded-lg` |
| 태그 | [Badge](badge.md) `tag`, 최대 2개, 사이 `spacing/1` |
| 브랜드명 | `tertiary` · `body/md-medium` |
| 제품명 | `foreground` · `body/md-medium` |
| 할인율 · 가격 | `muted-foreground` · `body/md-semibold` · `tabular-nums`, 사이 `spacing/1` |
| 별점 | 별 `icon/size-3` · `rating` / 숫자 `foreground` · `caption/md-regular` / 리뷰 수 `tertiary` · `caption/md-regular` |
| 액션 아이콘 | `icon/size-6` · `tertiary`, 누르는 영역 44 |

### variant별 배치

| variant | 썸네일 | 브랜드 위치 | 제품명 줄 수 | 썸네일 → 정보 | 정보 안 줄 사이 |
|---|---|---|---|---|---|
| `list` | 70 | 제품명 앞, 한 줄 | 1줄 | `spacing/3` | `spacing/2` |
| `compact` | 100 | 제품명 위 | 2줄 | `spacing/1` | `spacing/1` |
| `compare` | 80 (카드 안 가운데) | 제품명 위 | 2줄 | `spacing/3` | `spacing/1` |
| `featured` | 72 | 제품명 위 | 1줄 | `spacing/2` | `spacing/2` |

- `compare`의 정보 아래에 [Button](button.md) `default` `sm` "구매하기" (카드 폭)
- `featured`의 제품명은 `body/lg-regular`, 가격은 `body/lg-medium` (사진 위 대표 카드라 한 단계 크게)

## 상황

### 상태

| 상태 | 모양 | 근거 |
|---|---|---|
| 기본 | 상황표의 틀 | 완성본 |
| 눌림 | 카드 위에 `accent` 면이 잠깐 깔린다 | 대비 |
| 선택됨 (고르는 목록) | `primary` 1px 테두리 | 컴포넌트 페이지 `Card/L` activate · 결정 (그림자 제거) |
| 사용중 (`compact`) | 이미지 오른쪽 아래 [Badge](badge.md) `status` 사용중 | 완성본 |

### 내용

| 상황 | 규칙 |
|---|---|
| 이미지가 없을 때 | 썸네일 `accent` 면은 그대로, 가운데 `tertiary` 아이콘 (`Image`, `icon/size-6`) |
| 제품명이 길 때 | `list` · `featured` 1줄, `compact` · `compare` 2줄. 넘으면 말줄임 |
| 브랜드명이 길 때 | 1줄 말줄임 |
| 할인이 없을 때 | 가격만 |
| 별점이 없을 때 | 별점 줄을 숨긴다 |
| 태그가 3개 이상 | 앞의 2개만 |

### 놓이는 곳

| 위치 | variant · 틀 |
|---|---|
| 흰 화면 목록 | `list` 틀 없음, 항목 사이 16 |
| 가로 스크롤 | `compact`, 사이 8, 오른쪽은 화면 밖으로 |
| 2줄 그리드 (AI추천) | `compact`, 가로 사이 8, 세로 사이 16 |
| 바텀시트 안 | `list` 고르는 목록 틀 |
| 팝업 안 | `list` 편집 목록 (구분선 + 삭제 X) |
| 사진 위 | `featured` |

## 액션

| 액션 | 아이콘 | 언제 |
|---|---|---|
| 찜 | `Heart` (선 `tertiary` → 채움 `favorite`) | 비교 결과 카드 |
| 삭제 | `X` | 편집 목록 |
| 장바구니 | `ShoppingBag` | 사진 위 추천 카드 |

카드당 하나, 오른쪽 위에 둡니다.

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 카드 틀은 상황표를 따른다 | 🔒 고정 | 결정 |
| 정보 순서: 태그 → 브랜드 + 제품명 → 별점 또는 가격 | 🔒 고정 | 컴포넌트 페이지 `Card/L` |
| 태그 최대 2개 | 🔒 고정 | 결정 (Badge) |
| 할인율·가격은 `muted-foreground`, 피치 쓰지 않음 | 🔒 고정 | 결정 (Color) |
| 별점 숫자는 제품 카드에서 `foreground` | 🔒 고정 | 결정. 비교 결과 항목은 예외 (Color) |
| 선택됨은 `primary` 1px 테두리, 그림자 없음 | 🔒 고정 | 결정 |
| 액션 아이콘은 카드당 1개, 오른쪽 위 | 🔒 고정 | 대비 |
| 사용중 배지는 `compact` 이미지 오른쪽 아래 | 🔒 고정 | 완성본 |
| `list` 정보 줄을 별점/가격 중 고르기 | 🔓 열림 | 화면 목적에 맞게 |
| 2줄 그리드 / 가로 스크롤 | 🔓 열림 | 제품 수와 화면 길이에 맞게 |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `variant` | `list` · `compact` · `compare` · `featured` | `list` | 배치 |
| `frame` | `none` · `selectable` · `elevated` · `overlay` · `divided` | variant별 | 카드 틀 (훑어보기 · 고르기 · 비교 · 사진 위 · 편집) |
| `info` | `rating` · `price` | `price` | `list`의 정보 줄 |
| `selected` | boolean | `false` | 고르는 목록에서 선택 |
| `inUse` | boolean | `false` | `compact` 사용중 배지 |
| `action` | `favorite` · `remove` · `cart` · 없음 | 없음 | 오른쪽 위 아이콘 |
| `product` | { image, brand, name, tags, price, discount, rating, reviewCount } | 필수 | 제품 정보 |

```tsx
<ProductCard variant="list" info="price" product={p} />
<ProductCard variant="list" frame="selectable" info="rating" selected={picked} product={p} />
<ProductCard variant="compact" inUse product={p} />
<ProductCard variant="compare" frame="elevated" action="favorite" product={p} />
```

## 토큰

`accent` · `background` · `border-subtle` · `primary` · `tertiary` · `foreground` · `muted-foreground` · `rating` · `favorite` · `shadow/sm` · `radius/lg` · `radius/xl` · `spacing/1` · `spacing/2` · `spacing/3` · `spacing/4` · `body/md-medium` · `body/md-semibold` · `body/lg-regular` · `body/lg-medium` · `caption/md-regular` · `icon/size-3` · `icon/size-6`

## 접근성

- 카드 전체를 하나의 링크로 만들고, 접근성 이름은 "브랜드 제품명"
- 액션 아이콘은 별도 버튼: `aria-label="찜하기"`, `"삭제"`, `"장바구니에 담기"`. 찜은 `aria-pressed`
- 고르는 목록은 선택 상태를 `aria-selected`로 알린다
- 썸네일 이미지 `alt`는 제품명

## 같이 쓰는 부품

- [Badge](badge.md): 태그, 사용중
- [Button](button.md): 비교 카드의 구매하기
- [Chip](chip.md): 목록 위 칩 줄
- [Bottom Sheet](bottom-sheet.md): 고르는 목록이 들어가는 시트

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 훑어보는 목록 카드에 테두리·그림자 | 썸네일 면 + 여백 |
| 선택 표시에 그림자 | `primary` 1px 테두리 |
| 카드에 액션 아이콘 2개 이상 | 1개 |
| 할인율을 피치로 | `muted-foreground` |
| 태그 3개 이상 | 2개 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 홈 `Card/L` 그림자 (Elevation-1) | 틀 없음 |
| `Card/L` activate 그림자 | `primary` 테두리만 |
| `Card/L` 별 16, 숫자 #555, 리뷰 #B3B3B3 | 별 12, `foreground`, `tertiary` |
| `Card/S` 이미지 흰 면 + 테두리 #EAEAEA | `accent` 면 |
| `Card/S` 태그 면 gray/4 #EAEBEC | `accent` (Badge `tag`) |
| 화장대 등록 행 태그 3개 | 2개 |
| `card/Card-M` 모서리 12, 흰 90% | 그대로 (`featured`, `rounded-xl`) |
| 카드 썸네일 → 정보 14 | 12 |

## 출처

Figma 컴포넌트 페이지: `Card/L` (Default · activate · price), `Card/S`, `Card/M`, `card/Card-M`
완성본: 홈, 상황&성분별 추천, 기록, 결과 페이지, 제품비교, 분석 결과, 화장대 제품추가
