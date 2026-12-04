# Components

버튼부터 제품 카드까지 BEAUTYMATE 앱을 만드는 부품입니다.

13개 모두 `확정` (2026-12-04).

## 폴더 규칙

```
src/components/
├── ui/       ← shadcn/ui 원본. 토큰과 variant 추가만 한다
└── beauty/   ← BEAUTYMATE 전용 부품. ui/를 조립해서 만든다
```

## 목록

| 컴포넌트 | 서비스에서 쓰는 곳 | 베이스 | 위치 | 기존 Figma |
|---|---|---|---|---|
| [Button](button.md) | 비교하기, 구매하기, 추천 제품 더보기, 다시 진단하기 | shadcn Button | `ui/button` | CTA Button L, Tap/L |
| [Chip](chip.md) | 카테고리 필터 (클렌징·스킨·로션) | shadcn Toggle Group | `ui/toggle-group` | Tap (Property 1) |
| [Badge](badge.md) | 효능 태그, 집중 관리, 사용중, 성분 pill | shadcn Badge | `ui/badge` | Tap/Frame, chip |
| [Search Field](search-field.md) | 제품 검색, 화장대 등록 | shadcn Input Group | `beauty/search-field` | Searchbar, Searchbar/L |
| [Tabs](tabs.md) | 추천 제품 / 뷰티 트렌드 | shadcn Tabs | `ui/tabs` | TapButton |
| [Product Card](product-card.md) | 제품 목록, 비교 후보, 비교 결과 (별점·찜 포함) | shadcn Card | `beauty/product-card` | Card/L, Card/S, Card/M |
| [Header](header.md) | 홈, 결과, 상세 상단 | 직접 만듦 | `beauty/header` | Header, Top header |
| [Bottom Navigation](bottom-navigation.md) | 홈 · AI추천 · 비교 · 기록 · 마이 | 직접 만듦 | `beauty/bottom-nav` | Bottom navigation |
| [FAB](fab.md) | 카메라 촬영 메뉴 (얼굴·화장품·화장대) | Button + Popover | `beauty/fab-menu` | 카메라 버튼, Floating Camera Layer |
| [Bottom Sheet](bottom-sheet.md) | 비교할 제품 선택 | shadcn Drawer | `ui/drawer` | BottomSheet |
| [Dialog](dialog.md) | 화장대 제품 등록, 확인 팝업 | shadcn Dialog · Alert Dialog | `ui/dialog` | popup header |

**컴포넌트 페이지에 있어 추가하는 것**

| 컴포넌트 | 서비스에서 쓰는 곳 | 베이스 | 위치 | 기존 Figma |
|---|---|---|---|---|
| [Selection Button](selection-button.md) | 피부 상태 자가 평가 설문 선택지 (기본 · 선택됨 · 미선택) | shadcn Radio Group | `beauty/selection-button` | Selection button |
| [Shutter](shutter.md) | 카메라 촬영 버튼 (off 흰색 · on 세이지) | 직접 만듦 | `beauty/shutter` | shutter |

## 문서 틀

모든 컴포넌트 문서는 같은 순서로 씁니다.

```
# 이름
한 줄 설명 + 언제 쓰는가
## 이렇게 씁니다     핵심 규칙 3~5줄
## 종류 · 크기       variant · size 별로 언제 쓰는지
## 상황              원칙 4의 상태 · 내용 · 놓이는 곳
## 규칙              🔒 고정 / 🔓 열림 + 근거
## 속성              코드 속성 표 (이름 · 값 · 기본값 · 설명)
## 토큰
## 접근성
## 같이 쓰는 부품
## 하지 말 것
## 완성본에서 바뀌는 것 · 출처
```

### 규칙 표기

| 표기 | 뜻 |
|---|---|
| 🔒 고정 | 반드시 지킨다. 바꾸려면 문서를 먼저 고친다 |
| 🔓 열림 | 화면에 맞게 고를 수 있다. 고른 내용은 작업 보고에 적는다 |

| 근거 | 뜻 |
|---|---|
| 완성본 | 최종 시나리오 화면(39:1500)에 그렇게 되어 있다 |
| 컴포넌트 페이지 | Figma 컴포넌트 페이지(1:1636)에 정의되어 있다 |
| 결정 | 함께 정한 결정 기록에 있다 |
| 대비 | 화면에는 없지만 원칙 4에 따라 미리 정했다 |
