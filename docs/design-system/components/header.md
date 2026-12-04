# Header

화면 맨 위 영역입니다. 지금 어느 화면인지 알려주고, 뒤로 가거나 닫거나 검색·알림으로 가는 길을 둡니다. shadcn에 맞는 부품이 없어 직접 만듭니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 종류는 4가지: 메인(`main`) · 왼쪽 타이틀(`title`) · 뒤로가기(`back`) · 팝업(`modal`)
- 높이 46, 좌우 16, 아이콘 32 (누르는 영역 44)
- 어두운 화면에서는 `inverse` 톤
- 스크롤하면 위에 붙고, 아래에 옅은 선이 생긴다
- 오른쪽 액션은 최대 2개

## 베이스

`beauty/header` — 직접 만듭니다. 아이콘 버튼은 [Button](button.md) 규칙의 터치 영역(44)을 따릅니다.

---

## 종류 (variant)

| variant | 왼쪽 | 가운데 | 오른쪽 | 언제 쓰나 | 사용처 |
|---|---|---|---|---|---|
| `main` | 로고 | — | 검색 · 알림 | 하단 탭으로 들어오는 메인 화면 | 홈, AI추천, 기록 |
| `title` | 타이틀 (왼쪽 정렬) | — | 액션 (공유 등) | 화면 자체가 하나의 결과물인 곳 | 피부 진단 분석 결과 |
| `back` | 뒤로가기 | 타이틀 | (액션) | 한 단계 들어간 화면 | 제품 비교하기, 피부 상태 자가 평가 |
| `modal` | — | 타이틀 | 닫기 | 팝업·바텀시트 위쪽 | 화장대 제품 등록 |

## 톤 (tone)

| tone | 배경 | 아이콘·글자 | 언제 |
|---|---|---|---|
| `default` | `background` | `foreground` | 기본 |
| `inverse` | 투명 | `primary-foreground` (흰색) | 어두운 화면 (피부 진단 촬영) |

## 모양

| 요소 | 값 |
|---|---|
| 높이 | 46 (상태바 영역 별도) |
| 좌우 안쪽 | `spacing/4` (16) |
| 아이콘 | `icon/size-8` (32), 누르는 영역 44 |
| 오른쪽 아이콘 사이 | 누르는 영역끼리 붙인다 (아이콘 간격 12) |
| 로고 | SVG 이미지, 높이 14 |
| 가운데 타이틀 (`back` · `modal`) | `title/md-medium` (18) |
| 왼쪽 타이틀 (`title`) | `title/lg-medium` (20) |

가운데 타이틀은 오른쪽에 액션이 없어도 왼쪽 버튼과 같은 폭(44)의 빈 자리를 둬서 정확히 가운데에 놓습니다.

## 아이콘

| 쓰임 | Phosphor |
|---|---|
| 뒤로가기 | `CaretLeft` |
| 닫기 | `X` |
| 검색 | `MagnifyingGlass` |
| 알림 | `Bell` |
| 공유 | `ShareNetwork` |

## 상황

### 상태

| 상태 | 모양 | 근거 |
|---|---|---|
| 기본 (스크롤 전) | 아래 선 없음 | 완성본 |
| 스크롤 중 | 화면 위에 붙고, 아래에 `border-subtle` 1px 선 | 대비 |
| 새 알림 | 알림 아이콘 오른쪽 위 6px 점 (`warning`) | 대비 |
| 아이콘 눌림 | 아이콘 뒤 44 원형 `accent` 면이 잠깐 깔린다 | 대비 |

### 내용

| 상황 | 규칙 |
|---|---|
| 타이틀이 길 때 | 12자 이내. 넘으면 1줄 말줄임 |
| 오른쪽 액션 | 최대 2개 |
| 검색 화면 | `back` 왼쪽 + 오른쪽을 [Search Field](search-field.md) `sm`이 채운다 (타이틀 대신) |

### 놓이는 곳

| 상황 | 규칙 |
|---|---|
| 아래에 탭이 있을 때 | 헤더 아래 선 대신 탭 줄의 선이 그 역할을 한다 |
| 사진이 있는 화면 | `main` 헤더는 사진 위에 올리지 않는다. 사진은 헤더 아래에서 시작한다 |
| 어두운 화면 | `inverse` 톤 |
| 팝업·시트 안 | `modal`, 팝업 위쪽 |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 높이 46, 좌우 16 | 🔒 고정 | 컴포넌트 페이지 `Header` Type=Logo · 결정 (44 → 46 통일) |
| 아이콘 32, 누르는 영역 44, `aria-label` | 🔒 고정 | 결정 (Icon) |
| 가운데 타이틀은 양쪽 균형 맞춤 | 🔒 고정 | 결정 |
| 로고는 이미지. 글자로 다시 만들지 않는다 | 🔒 고정 | 컴포넌트 페이지 |
| 오른쪽 액션 최대 2개 | 🔒 고정 | 대비 |
| 어두운 화면은 `inverse` | 🔒 고정 | 완성본 촬영 화면 |
| 스크롤 시 붙고 아래 선 | 🔓 열림 | 대비. 짧은 화면은 붙이지 않아도 된다 |
| 새 알림 점 | 🔓 열림 | 대비. 알림 기능이 생기면 |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `variant` | `main` · `title` · `back` · `modal` | `back` | 종류 |
| `tone` | `default` · `inverse` | `default` | 배경 밝기 |
| `title` | string | — | `title` · `back` · `modal`의 타이틀 |
| `actions` | 아이콘 버튼 최대 2개 | 없음 | 오른쪽 액션 |
| `onBack` / `onClose` | function | — | 뒤로가기 / 닫기 |
| `sticky` | boolean | `true` | 스크롤 시 위에 붙기 |
| `hasNotification` | boolean | `false` | 알림 점 |

```tsx
<Header variant="main" actions={[<SearchButton />, <BellButton />]} />
<Header variant="back" title="제품 비교하기" onBack={goBack} />
<Header variant="modal" title="화장대 제품 등록" onClose={close} />
<Header variant="back" tone="inverse" onBack={goBack} />
```

## 토큰

`background` · `foreground` · `primary-foreground` · `border-subtle` · `accent` · `warning` · `spacing/4` · `icon/size-8` · `title/md-medium` · `title/lg-medium`

## 접근성

- `<header>` 요소 안에 화면 제목을 `h1`로 둔다 (`main`은 로고 이미지의 `alt="BEAUTYMATE"`가 제목)
- 아이콘 버튼마다 `aria-label`: "뒤로", "닫기", "검색", "알림", "공유"
- 새 알림이 있으면 알림 버튼 이름에 포함: "알림, 새 알림 있음"

## 같이 쓰는 부품

- [Tabs](tabs.md): 헤더 바로 아래
- [Search Field](search-field.md): 검색 화면에서 헤더 안
- [Bottom Sheet](bottom-sheet.md): `modal` 헤더

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 화면마다 다른 헤더 높이 (44, 46) | 46 |
| 오른쪽 액션 3개 이상 | 최대 2개 |
| 어두운 화면에 검정 아이콘 | `inverse` |
| 로고를 글자로 다시 만들기 | 로고 이미지 |
| 가운데 타이틀이 한쪽으로 쏠림 | 양쪽 빈 자리로 균형 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 뒤로가기형 헤더 높이 44, 좌우 15 | 46, 16 |
| 헤더 아이콘 24 · 28 · 34 | 32 |
| 아이콘 세트 혼용 | Phosphor |

## 출처

Figma 컴포넌트 페이지: `Header` (Type = Logo / Text), `Header` (뒤로가기), `popup header`
완성본: 홈, 상황&성분별 추천, 기록, 결과 페이지, 제품비교, 피부진단 기본정보 및 설문, 피부진단 촬영, 화장대 제품추가
