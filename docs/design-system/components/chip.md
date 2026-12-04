# Chip

목록을 거르는 선택형 pill입니다. 같은 화면 안에서 보여줄 제품을 카테고리·상황·출처로 좁히거나 바꿀 때 씁니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 선택 안 된 칩은 회색 면(`accent`), 선택된 칩은 세이지 면(`selected`)
- 한 줄로 가로 스크롤한다. 줄바꿈하지 않는다
- 기본은 하나만 선택한다
- 같은 목록을 좁히는 칩은 첫 칩을 "전체"로 둔다
- 누를 수 없는 정보는 Chip이 아니라 [Badge](badge.md)

## 베이스

```bash
npx shadcn@latest add toggle-group
```

칩 줄은 `ToggleGroup`, 칩 하나는 `ToggleGroupItem`입니다.

---

## Chip · Tabs · Badge 구분

| 부품 | 하는 일 | 예 |
|---|---|---|
| **Chip** | 같은 화면 안에서 목록을 거르거나 바꾼다 | 클렌징 · 스킨 · 로션 |
| [Tabs](tabs.md) | 화면 내용 묶음을 통째로 바꾼다 | 추천 제품 / 뷰티 트렌드 |
| [Badge](badge.md) | 정보를 붙인다. 누를 수 없다 | 수분, 사용중 |

## 종류

칩은 모양이 한 가지입니다. 대신 **칩 줄의 성격**에 따라 "전체" 칩 여부가 달라집니다.

| 칩 줄 | 하는 일 | "전체" | 처음 선택 | 사용처 |
|---|---|---|---|---|
| **좁히는 칩** | 같은 목록을 카테고리·상황으로 좁힌다 | 첫 칩 "전체" | "전체" | 홈 뷰티트렌드, 기록, AI추천 상황별 |
| **바꾸는 칩** | 보여줄 목록 자체를 바꾼다 (출처, 고민) | 없음 | 첫 칩 | 비교 시트(추천 · 내 화장품 · 찜한제품), AI추천 내 피부 맞춤(모공 · 수분 · 탄력 · 미백) |

## 크기

| 항목 | 값 |
|---|---|
| 높이 | 32 |
| 모서리 | `rounded-full` |
| 좌우 안쪽 | `spacing/4` (16) |
| 칩 사이 | `spacing/1-5` (6) |
| 칩 줄 시작·끝 | 화면 여백 16 |

크기는 한 가지입니다.

## 상황

### 상태

| 상태 | 면 | 글자 | 근거 |
|---|---|---|---|
| 선택됨 | `selected` | `selected-foreground` · `body/md-semibold` | 완성본 |
| 선택 안 됨 | `accent` | `primary-text` · `body/md-regular` | 결정 |
| 눌림 | `border` (한 단계 진한 회색) | `primary-text` | 대비 |
| 비활성 | `accent` | `disabled` | 대비 |

- **비활성:** 그 칩을 골랐을 때 보여줄 제품이 0개일 때
- 선택되면 색과 굵기가 함께 바뀐다

### 내용

| 상황 | 규칙 |
|---|---|
| 칩이 많을 때 | 한 줄 가로 스크롤. 오른쪽 끝 칩은 화면 밖으로 이어진다 |
| 글자가 길 때 | 6자 이내로 쓴다. 말줄임표로 자르지 않는다 (잘리면 무엇을 고르는지 알 수 없다) |
| 칩이 1개뿐일 때 | 칩 줄을 보여주지 않는다 |
| 개수 · 아이콘 | 넣지 않는다 |

### 놓이는 곳

| 배경 | 규칙 |
|---|---|
| 흰 화면 | 기본 |
| 시트 안 | 기본과 같다 |
| 어두운 사진 위 | 기본과 같다. 회색 면이라 경계가 보인다 |
| 위치 | 섹션 제목 아래 `spacing/4` (16), 칩 줄 → 목록 `spacing/3` (12) |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 선택 안 됨은 `accent` 면, 선택됨은 `selected` 면 | 🔒 고정 | 결정 (칩·배경 분리) |
| 높이 32, 완전 원형 모서리 | 🔒 고정 | 컴포넌트 페이지 `Tap` |
| 한 줄 가로 스크롤, 줄바꿈 없음 | 🔒 고정 | 완성본 홈 · AI추천 · 기록 |
| 기본은 하나만 선택 | 🔒 고정 | 완성본 모든 칩 줄 |
| 좁히는 칩은 첫 칩 "전체" | 🔒 고정 | 결정 |
| 라벨 6자 이내 | 🔓 열림 | 대비. 넘으면 문구를 줄이고 보고한다 |
| 여러 개 선택 필터 | 🔓 열림 | 대비. 필요한 화면에서만, 같은 모양으로 |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `type` (칩 줄) | `single` · `multiple` | `single` | 하나만 / 여러 개 선택 |
| `value` / `defaultValue` (칩 줄) | string | 첫 칩 | 선택된 칩 |
| `onValueChange` (칩 줄) | function | — | 선택이 바뀔 때 |
| `value` (칩) | string | 필수 | 칩의 값 |
| `disabled` (칩) | boolean | `false` | 비활성 |
| children (칩) | string | 필수 | 보이는 글자이자 접근성 이름 |

```tsx
<ToggleGroup type="single" defaultValue="all" className="flex gap-1.5 overflow-x-auto px-4">
  <ToggleGroupItem value="all">전체</ToggleGroupItem>
  <ToggleGroupItem value="cleansing">클렌징</ToggleGroupItem>
  <ToggleGroupItem value="skin">스킨</ToggleGroupItem>
</ToggleGroup>
```

`ToggleGroupItem` 스타일:

```tsx
"h-8 shrink-0 rounded-full px-4 bg-accent text-primary-text text-body-md-regular " +
"active:bg-border disabled:text-disabled " +
"data-[state=on]:bg-selected data-[state=on]:text-selected-foreground data-[state=on]:text-body-md-semibold"
```

## 토큰

`accent` · `selected` · `selected-foreground` · `primary-text` · `border` · `disabled` · `radius/full` · `spacing/4` · `spacing/1-5` · `spacing/3` · `body/md-semibold` · `body/md-regular`

## 접근성

- 칩 줄은 `ToggleGroup`이 선택 상태(`aria-pressed` / `aria-checked`)를 알려준다
- 보이는 높이는 32지만 누르는 영역은 위아래로 넓혀 44를 맞춘다
- 칩 글자가 곧 접근성 이름이다. 아이콘만 있는 칩은 만들지 않는다

## 같이 쓰는 부품

- [Product Card](product-card.md): 칩 줄 바로 아래 목록
- [Bottom Sheet](bottom-sheet.md): 비교할 제품 선택 시트 안의 칩 줄
- [Tabs](tabs.md): 탭 아래에 칩 줄이 올 수 있다 (AI추천)

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 칩을 두 줄로 줄바꿈 | 한 줄 가로 스크롤 |
| 선택 안 된 칩을 흰 배경만으로 (경계 없음) | `accent` 면 |
| 긴 라벨을 말줄임표로 자르기 | 6자 이내로 줄여 쓰기 |
| 누를 수 없는 정보를 칩으로 | Badge |
| 칩으로 화면 전체 내용을 바꾸기 | Tabs |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 선택 안 된 칩 흰 배경 | `accent` 회색 면 |
| 선택 안 된 칩 글자 sage/9 (`primary/pressed`) | `primary-text` (sage/8) |
| 홈 뷰티트렌드 "클렌징 · 스킨 · 로션" | 첫 칩 "전체" 추가 |

## 출처

Figma 컴포넌트 페이지: `Tap` (Property 1 = on/off)
완성본: 홈, 상황&성분별 추천, 기록, 제품비교 선택 시트
