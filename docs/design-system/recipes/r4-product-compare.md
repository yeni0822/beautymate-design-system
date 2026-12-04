# R4. 제품 비교

비교할 제품 두 개를 고르고, 항목별로 나란히 비교한 결과를 보여주는 흐름입니다. 비교 결과는 항목마다 "답"을 알려주는 화면입니다.

## 언제

하단 탭 "비교"에서, 또는 제품 상세에서 "비교하기"를 눌렀을 때.

## 흐름

| 단계 | 화면 |
|---|---|
| 1 | 비교 화면 + [Bottom Sheet](../components/bottom-sheet.md) "제품을 선택해주세요" |
| 2 | 두 개를 고르면 "비교하기(2/2)" 활성 → 비교 결과 |

## 조립 순서

### 1. 비교할 제품 선택 (Bottom Sheet)

| 순서 | 부품 | 종류 · 값 | 아래 간격 |
|---|---|---|---|
| 1 | 시트 제목 | "제품을 선택해주세요" | `spacing/4` |
| 2 | [Search Field](../components/search-field.md) | `md` | `spacing/4` |
| 3 | [Chip](../components/chip.md) 줄 | 바꾸는 칩: 추천 · 내 화장품 · 찜한제품 ("전체" 없음) | `spacing/3` |
| 4 | [Product Card](../components/product-card.md) 목록 | `list`, 고르는 목록 틀, `info="rating"`, 사이 `spacing/2` | |
| 고정 | 하단 CTA | [Button](../components/button.md) `default` `lg` "비교하기(n/2)". 2개 전에는 비활성 | |

시트 뒤 화면 위쪽에는 안내 "비교할 제품을 선택해 주세요" + "최대 3개까지 비교가능" + 오른쪽 "비교 내역 >"(Button `ghost` `sm`)이 있습니다.

### 2. 비교 결과

| 순서 | 부품 · 섹션 | 종류 · 값 | 아래 간격 |
|---|---|---|---|
| 1 | [Header](../components/header.md) | `back` "제품 비교하기" | `spacing/4` |
| 2 | 비교 카드 2개 | Product Card `compare`, 나란히 비교 틀(`shadow/sm`), 찜 액션, 사이 `spacing/3` | `spacing/6` |
| 3 | 비교 항목 줄 | 피부 타입별 적합도 (점수 막대 포함) | `spacing/5` |
| 4 | 비교 항목 줄 | 주요 효과 · 주요 키워드 · 알레르기 유발 성분 · 가격 · 리뷰 | `spacing/5` 씩 |
| 고정 | [Bottom Navigation](../components/bottom-navigation.md) | "비교" 선택 | |

## 레시피 안 요소

| 요소 | 모양 |
|---|---|
| 비교 항목 줄 | 가운데 항목 이름(`body/md-medium` · `muted-foreground`) 양옆으로 `border-subtle` 선. 아래에 두 값을 카드 위치에 맞춰 좌우로 (`body/md-regular` · `foreground`, 가운데 정렬) |
| 점수 막대 | 점수 `body/lg-medium` (더 적합한 쪽 `success`, 다른 쪽 `muted-foreground`) → 막대 높이 4, 바탕 `border-subtle`, 채움 `primary` / `disabled`, `rounded-full` → 판정 `body/md-regular` · `muted-foreground` ("매우 적합", "적합") |
| 주의 값 | 알레르기 유발 성분이 있으면 `warning` ("향료 1종"), 아래 성분 이름 `caption/md-regular` · `muted-foreground`. 없으면 "없음" `muted-foreground` |
| 리뷰 값 | 별 `icon/size-4` · `rating` + 숫자 **`rating`** (이 화면 예외) + 리뷰 수 `tertiary` |

## 빈칸

| 빈칸 | 예 |
|---|---|
| 비교 항목 | 적합도 · 주요 효과 · 키워드 · 알레르기 성분 · 가격 · 리뷰 |
| 각 제품 값 | 92점 매우 적합 / 수분 세럼 보습·결 개선 … |

## 화면 상태

| 상태 | 모양 |
|---|---|
| 고른 제품이 1개 | 시트 CTA "비교하기(1/2)" 비활성 |
| 비교 결과 로딩 | 카드와 항목 줄 자리에 `accent` 블록 |
| 비교 값이 없는 항목 | 그 칸에 "정보 없음" `muted-foreground` |
| 오류 | "비교하지 못했어요" + "다시 시도하기" |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 고르기는 Bottom Sheet, 결과는 화면 | 🔒 고정 | 완성본 |
| 시트의 칩은 바꾸는 칩 ("전체" 없음) | 🔒 고정 | 결정 (Chip) |
| 비교 카드는 `shadow/sm` | 🔒 고정 | 결정 (카드 틀) |
| 더 적합한 쪽 점수만 `success` | 🔒 고정 | 완성본 · 원칙 2 |
| 알레르기 유발 성분은 `warning` | 🔒 고정 | 결정 (Color) |
| 리뷰 숫자 `rating` (이 화면만) | 🔒 고정 | 결정 (Color 예외) |
| 비교 항목 종류·순서 | 🔓 열림 | 제품 종류에 맞게 |
| 비교 개수 (지금 2개, 최대 3개 안내) | 🔓 열림 | 3개 비교 화면은 추가 정의 필요 |

## 뼈대 코드

```tsx
<Screen>
  <Header variant="back" title="제품 비교하기" onBack={goBack} />
  <CompareCards>
    {products.map((p) => <ProductCard key={p.id} variant="compare" frame="elevated" action="favorite" product={p} />)}
  </CompareCards>
  <CompareRow title="피부 타입별 적합도"><ScoreBar a={92} b={78} /></CompareRow>
  <CompareRow title="알레르기 유발 성분" a="없음" b={<WarningValue label="향료 1종" detail="리날룰" />} />
  <CompareRow title="리뷰" a={<Rating value={4.61} emphasis />} b={<Rating value={4.68} emphasis />} />
  <BottomNav current="compare" />
</Screen>
```
