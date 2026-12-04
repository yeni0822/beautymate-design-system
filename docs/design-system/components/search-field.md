# Search Field

제품을 찾는 검색어 입력창입니다. 비교할 제품 선택, 화장대 제품 등록처럼 제품을 골라 담는 화면의 위쪽에 둡니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 회색 면(`accent`) 위에 안내 문구, 오른쪽에 돋보기
- 화면·시트·팝업 안에서는 `md`(44), 헤더 안에서는 `sm`(36)
- 입력 중에는 `primary` 1px 테두리, 값이 있으면 지우기 버튼
- 안내 문구는 무엇으로 검색할 수 있는지 알려주고, 느낌표를 쓰지 않는다

## 베이스

```bash
npx shadcn@latest add input-group
```

`beauty/search-field`로 감싸서 씁니다.

---

## 크기

| size | 높이 | 모서리 | 좌우 안쪽 | 언제 쓰나 | 근거 |
|---|---|---|---|---|---|
| `md` | 44 | `rounded-lg` | `spacing/4` | 화면·바텀시트·팝업 위쪽 | 컴포넌트 페이지 `Searchbar/L` |
| `sm` | 36 | `rounded-lg` | `spacing/3` | 헤더 안 (검색 화면의 상단 바) | 대비 |

두 크기 모두 글자는 `body/md-medium`, 돋보기는 `icon/size-6`입니다. 폭은 들어 있는 영역을 채웁니다.

## 해부도

| 요소 | 토큰 | 위치 |
|---|---|---|
| 면 | `accent` | — |
| 안내 문구 | `tertiary` · `body/md-medium` | 왼쪽 |
| 입력한 글자 | `foreground` · `body/md-medium` | 왼쪽 |
| 지우기 버튼 | `X` · `icon/size-4` · `tertiary` | 돋보기 왼쪽, 값이 있을 때만 |
| 돋보기 | `MagnifyingGlass` · `icon/size-6` · `foreground` | 오른쪽 |

## 상황

### 상태

| 상태 | 모양 | 근거 |
|---|---|---|
| 기본 | `accent` 면 + 안내 문구 | 완성본 |
| 입력 중 (포커스) | 면 그대로 + 1px `primary` 테두리 (안쪽) | 대비. 설문 선택지 "선택됨"과 같은 표현 |
| 입력됨 | 글자 `foreground` + 지우기 버튼 | 대비 |
| 비활성 | 안내 문구·아이콘 `disabled` | 대비 |

### 내용

| 상황 | 규칙 |
|---|---|
| 입력이 길 때 | 한 줄로 두고 왼쪽으로 밀려 나간다. 줄바꿈하지 않는다 |
| 검색 결과가 없을 때 | 검색창은 그대로. 아래 목록 자리에 "검색 결과가 없어요"와 다른 방법(예: 제품 촬영으로 등록하기)을 보여준다 |
| 안내 문구 | 무엇으로 검색할 수 있는지 쓴다. 예: "제품명이나 브랜드로 검색". 화면마다 내용은 바꿔도 형식은 같게 |

### 놓이는 곳

| 위치 | size | 규칙 |
|---|---|---|
| 바텀시트 · 팝업 | `md` | 제목 바로 아래, 좌우 여백 16 |
| 화면 위쪽 | `md` | 헤더 바로 아래 |
| 헤더 안 | `sm` | 뒤로가기 오른쪽을 채운다. [Header](header.md) 참고 |
| 흰 배경 | — | 기본. 회색 면이 경계를 만든다 |

## 동작

- 돋보기는 **표시용**이다. 누르는 버튼이 아니다
- 검색은 키보드의 "검색" 키(`enterKeyHint="search"`) 또는 입력할 때마다 결과가 바뀌는 방식
- 지우기 버튼을 누르면 값이 지워지고 입력 상태가 유지된다

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 면은 `accent`, 안내 문구는 `tertiary` | 🔒 고정 | 결정 (회색 면 · Color) |
| 돋보기는 오른쪽, 표시용 | 🔒 고정 | 컴포넌트 페이지 `Searchbar` |
| 값이 있으면 지우기 버튼 | 🔒 고정 | 대비 |
| 입력 중 1px `primary` 테두리 | 🔒 고정 | 대비 · 설문 선택지와 일관 |
| 안내 문구에 느낌표 없음 | 🔒 고정 | 결정 |
| 헤더 안에서는 `sm` | 🔓 열림 | 대비. 헤더 높이 46에 맞춤 |
| 결과 없음 안내 문구와 대체 방법 | 🔓 열림 | 대비. 화면에 맞게 쓰고 보고한다 |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `size` | `md` · `sm` | `md` | 크기 |
| `placeholder` | string | 필수 | 안내 문구. 라벨 대신 접근성 이름으로도 쓰인다 |
| `value` / `onChange` | string / function | — | 입력값 |
| `onClear` | function | — | 지우기 버튼을 눌렀을 때 |
| `disabled` | boolean | `false` | 비활성 |

```tsx
<SearchField placeholder="제품명이나 브랜드로 검색" value={q} onChange={setQ} onClear={() => setQ("")} />
```

## 토큰

`accent` · `tertiary` · `foreground` · `primary` · `disabled` · `radius/lg` · `spacing/4` · `spacing/3` · `body/md-medium` · `icon/size-6` · `icon/size-4`

## 접근성

- 보이는 라벨이 없으므로 `aria-label`을 안내 문구와 같게 단다
- 지우기 버튼에 `aria-label="검색어 지우기"`
- 돋보기는 장식이므로 `aria-hidden`
- `sm`은 높이 36이지만 누르는 영역은 위아래로 넓혀 44를 맞춘다

## 같이 쓰는 부품

- [Bottom Sheet](bottom-sheet.md): 비교할 제품 선택 시트 위쪽
- 화장대 제품 등록 팝업 위쪽
- [Header](header.md): 검색 화면의 상단 바 안 (`sm`)
- [Product Card](product-card.md): 검색창 아래 결과 목록

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 흰 면 + 테두리 검색창 | `accent` 면 |
| 돋보기를 눌러야 검색되게 | 키보드 "검색" 키, 실시간 결과 |
| 안내 문구에 느낌표 | "제품명이나 브랜드로 검색" |
| 40처럼 터치 기준보다 작은 높이 | `md` 44 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| `Searchbar` 높이 40 | 44 (`md`) |
| 면 #F7F7F8 (`muted`) | `accent` #F4F4F5 |
| 안내 문구 `muted-foreground` | `tertiary` |
| 돋보기 Iconamoon | Phosphor `MagnifyingGlass` |
| "추가하고 싶은 제품을 검색하세요!" | "제품명이나 브랜드로 검색" (느낌표 없음) |

## 출처

Figma 컴포넌트 페이지: `Searchbar`, `Searchbar/L`
완성본: 제품비교 선택 시트, 화장대 제품추가
