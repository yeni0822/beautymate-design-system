# Tabs

한 화면 안에서 같은 수준의 내용 묶음을 나눠 보여주는 탭 줄입니다. "추천 제품 / 뷰티 트렌드"처럼 같은 메뉴 안의 내용을 통째로 바꿀 때 씁니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 선택된 탭은 검정 글자 + 2px 검정 밑줄, 선택 안 된 탭은 회색 글자
- 첫 탭 글자는 화면 여백 16에 맞춘다. 밑줄은 글자 폭만큼
- 탭은 2~4개, 6자 이내
- 다른 화면으로 이동할 때는 쓰지 않는다. 그건 [Bottom Navigation](bottom-navigation.md)
- 같은 목록을 거를 때는 쓰지 않는다. 그건 [Chip](chip.md)

## 베이스

```bash
npx shadcn@latest add tabs
```

shadcn 기본은 회색 상자 모양입니다. BEAUTYMATE는 **밑줄 모양**으로 바꿔서 씁니다.

---

## Tabs · Chip · Bottom Navigation 구분

| 부품 | 하는 일 | 예 |
|---|---|---|
| **Tabs** | 같은 화면 안에서 내용 묶음을 통째로 바꾼다 | 추천 제품 / 뷰티 트렌드 |
| [Chip](chip.md) | 지금 보이는 목록을 거르거나 바꾼다 | 전체 · 클렌징 · 스킨 |
| [Bottom Navigation](bottom-navigation.md) | 다른 화면(메뉴)으로 이동한다 | 홈 · AI추천 · 비교 · 기록 · 마이 |

## 모양

| 요소 | 값 |
|---|---|
| 탭 줄 높이 | 40 (글자 행간 24 + 위아래 `spacing/2`) |
| 탭 줄 아래 선 | 1px `border`, 화면 폭 전체 |
| 첫 탭 시작 | 화면 여백 `spacing/4` (16) |
| 탭 사이 | `spacing/6` (24) |
| 선택됨 | `foreground` · `body/lg-semibold` + 2px `foreground` 밑줄 (글자 폭) |
| 선택 안 됨 | `muted-foreground` · `body/lg-regular` |

> **참고**
> 탭 줄 아래 선은 "회색 면으로 구분" 원칙의 예외입니다. 선택된 밑줄이 올라앉을 기준선이 필요해서 둡니다.

## 상황

### 상태

| 상태 | 글자 | 밑줄 | 근거 |
|---|---|---|---|
| 선택됨 | `foreground` · semibold | 2px `foreground` | 완성본 |
| 선택 안 됨 | `muted-foreground` · regular | 없음 | 완성본 |
| 눌림 | `foreground` · regular | 없음 | 대비 |
| 비활성 | `disabled` · regular | 없음 | 대비 |

### 내용

| 상황 | 규칙 |
|---|---|
| 탭 개수 | 2~4개. 5개 이상이면 가로 스크롤. 1개뿐이면 탭을 쓰지 않는다 |
| 글자가 길 때 | 6자 이내. 자르지 않는다 |
| 개수 표시 | 필요하면 탭 이름 뒤에 숫자. 숫자는 탭 글자와 같은 색·굵기, 사이 `spacing/1` (예: "사용중 3") |

### 놓이는 곳

| 상황 | 규칙 |
|---|---|
| 위치 | 헤더 바로 아래 |
| 스크롤할 때 | 헤더 아래에 붙어서 따라온다 (sticky) |
| 탭 아래 칩 | 함께 쓸 수 있다. 탭 = 내용 묶음, 칩 = 그 안의 목록 거르기 |
| 배경 | `background` (흰색) |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 선택된 탭은 2px 검정 밑줄 + semibold. 브랜드색을 쓰지 않는다 | 🔒 고정 | 컴포넌트 페이지 · 완성본 |
| 선택 안 된 탭 글자는 `muted-foreground` | 🔒 고정 | 완성본 · 결정 (탭 이름은 읽어야 하는 정보) |
| 첫 탭 글자를 화면 여백 16에 맞춘다 | 🔒 고정 | 결정 (글자 시작선 맞춤) |
| 다른 화면으로 이동할 때는 쓰지 않는다 | 🔒 고정 | 결정 |
| 탭 2~4개, 6자 이내 | 🔒 고정 | 대비 |
| 스크롤 시 헤더 아래 붙음 | 🔓 열림 | 대비. 짧은 화면은 붙이지 않아도 된다 |
| 개수 표시 | 🔓 열림 | 대비. 필요한 화면에서만 |
| 좌우 스와이프로 전환 | 🔓 열림 | 대비 |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `value` / `defaultValue` | string | 첫 탭 | 선택된 탭 |
| `onValueChange` | function | — | 탭이 바뀔 때 |
| `TabsTrigger` `value` | string | 필수 | 탭의 값 |
| `TabsTrigger` `disabled` | boolean | `false` | 비활성 |
| `count` | number | 없음 | 탭 이름 뒤 숫자 |

```tsx
<Tabs defaultValue="recommend">
  <TabsList className="h-10 w-full justify-start gap-6 rounded-none border-b border-border bg-transparent px-4">
    <TabsTrigger value="recommend">추천 제품</TabsTrigger>
    <TabsTrigger value="trend">뷰티 트렌드</TabsTrigger>
  </TabsList>
  <TabsContent value="recommend">…</TabsContent>
</Tabs>
```

`TabsTrigger` 스타일:

```tsx
"relative h-full px-0 text-body-lg-regular text-muted-foreground " +
"active:text-foreground disabled:text-disabled " +
"data-[state=active]:text-body-lg-semibold data-[state=active]:text-foreground " +
"data-[state=active]:after:absolute data-[state=active]:after:inset-x-0 data-[state=active]:after:bottom-0 " +
"data-[state=active]:after:h-0.5 data-[state=active]:after:bg-foreground"
```

## 토큰

`foreground` · `muted-foreground` · `disabled` · `border` · `background` · `spacing/2` · `spacing/4` · `spacing/6` · `spacing/1` · `body/lg-semibold` · `body/lg-regular`

## 접근성

- shadcn Tabs가 `role="tablist"`, `aria-selected`를 알려준다
- 누르는 영역은 글자보다 넓게: 높이 40 × 글자 폭 + 좌우 12
- 키보드 좌우 화살표로 탭을 옮길 수 있다 (shadcn 기본)

## 같이 쓰는 부품

- [Header](header.md): 탭 줄은 헤더 바로 아래
- [Chip](chip.md): 탭 아래 목록 거르기

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 세이지 밑줄 | 검정 밑줄 |
| 선택 안 된 탭에 `tertiary` | `muted-foreground` |
| 탭으로 다른 메뉴 화면 이동 | Bottom Navigation |
| 탭으로 같은 목록 거르기 | Chip |
| 탭 글자를 화면 여백보다 안쪽에서 시작 | 화면 여백 16에 맞춤 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 탭 위아래 안쪽 9 | 8 |
| 탭 좌우 안쪽 16 (첫 탭 글자가 32에서 시작) | 첫 탭 글자 16에서 시작, 탭 사이 24, 밑줄은 글자 폭 |
| 컴포넌트 페이지 기본 글자 "추전 제품" | "추천 제품" (오타) |

## 출처

Figma 컴포넌트 페이지: `Tap` (State = Select / UnSelect)
완성본: 상황&성분별 추천 (`TapButton`)
