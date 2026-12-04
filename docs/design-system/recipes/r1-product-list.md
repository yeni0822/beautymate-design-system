# R1. 제품 목록 화면

하단 탭 메뉴의 첫 화면입니다. 맨 위 대표 영역 아래로 제품 목록 섹션이 이어집니다.

## 언제

홈, AI추천, 기록처럼 하단 탭으로 들어오는 메뉴 첫 화면.

## 조립 순서

| 순서 | 부품 | 종류 · 값 | 아래 간격 |
|---|---|---|---|
| 1 | [Header](../components/header.md) | `main` (로고 + 검색 · 알림) | 0 |
| 2 | [Tabs](../components/tabs.md) | 메뉴 안에 내용 묶음이 둘 이상일 때만 (AI추천) | 0 |
| 3 | 대표 영역 | 아래 표에서 하나 | `spacing/8` |
| 4 | 섹션 제목 | `title/md-semibold`, 좌우 16 | `spacing/4` |
| 5 | [Chip](../components/chip.md) 줄 | 목록을 거를 때만 | `spacing/3` |
| 6 | [Product Card](../components/product-card.md) 목록 | 훑어보는 목록 (틀 없음) | `spacing/8` |
| 7 | 4~6을 섹션 수만큼 반복 | | |
| 8 | 하단 여백 | 하단 탭 높이 + `spacing/4` | |
| 고정 | [FAB](../components/fab.md) | 오른쪽 16, 하단 탭 위 16 | |
| 고정 | [Bottom Navigation](../components/bottom-navigation.md) | 현재 메뉴 선택 | |

### 대표 영역

| 화면 | 대표 영역 |
|---|---|
| 홈 | 인사말(`title/lg-semibold` + `body/md-regular` · `muted-foreground`) → 배너 (사진 + 제목 + [Button](../components/button.md) `inverse` `md`) |
| AI추천 | 사진 + [Badge](../components/badge.md) `overlay` + 제목 + [Product Card](../components/product-card.md) `featured` |
| 기록 | 사진 + Badge `overlay` (최근 진단일) + 제목 + 정보 카드 |

### 목록 배치

| 배치 | Product Card | 언제 |
|---|---|---|
| 세로 목록 | `list`, 항목 사이 16 | 정보를 읽으며 비교 (홈 뷰티트렌드) |
| 가로 스크롤 | `compact`, 사이 8 | 많은 제품을 빠르게 훑기 (기록) |
| 2줄 그리드 + 가로 스크롤 | `compact`, 가로 8 · 세로 16 | 한 섹션에 제품이 많을 때 (AI추천) |

## 빈칸

| 빈칸 | 예 |
|---|---|
| 대표 영역 문구·사진 | "나에게 딱 맞는 스킨케어" |
| 섹션 제목 | "뷰티트렌드", "현재 사용중인 제품" |
| 칩 목록 | 전체 · 클렌징 · 스킨 · 로션 |
| 제품 데이터 | 브랜드, 제품명, 태그, 가격 또는 별점 |

## 화면 상태

| 상태 | 모양 |
|---|---|
| 로딩 | 카드 자리에 썸네일·글자 크기의 `accent` 블록 |
| 섹션이 비었을 때 | 섹션 제목은 두고, 목록 자리에 안내. 예: 기록 "아직 등록한 제품이 없어요" + Button `ghost` "화장대 촬영하기" |
| 칩 결과가 비었을 때 | 그 칩은 비활성 ([Chip](../components/chip.md) 규칙) |
| 오류 | 섹션 자리에 "제품을 불러오지 못했어요" + "다시 시도하기" |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 섹션 사이는 빈 공간 32 (회색 띠 없음) | 🔒 고정 | 결정 (Layout 섹션 구분) |
| 섹션 제목 → 내용 16, 칩 → 목록 12 | 🔒 고정 | 결정 (Layout) |
| 목록 카드는 틀 없음 | 🔒 고정 | 결정 (카드 틀) |
| 화면 배경 흰색 | 🔒 고정 | 결정 |
| 대표 영역 구성 | 🔓 열림 | 화면 목적에 맞게 |
| 목록 배치 (세로 / 가로 / 그리드) | 🔓 열림 | 제품 수와 화면 길이에 맞게 |

## 뼈대 코드

```tsx
<Screen>
  <Header variant="main" actions={[<SearchButton />, <BellButton />]} />
  <HeroBanner />                                   {/* 대표 영역 */}
  <Section title="뷰티트렌드">
    <ChipGroup items={["전체", "클렌징", "스킨", "로션"]} />
    <ProductList variant="list" info="price" items={products} />
  </Section>
  <FabMenu />
  <BottomNav current="home" />
</Screen>
```
