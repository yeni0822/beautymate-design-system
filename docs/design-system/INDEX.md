# BEAUTYMATE Design System — INDEX

UI 작업에 필요한 문서를 찾는 목차입니다. UI를 만들거나 고칠 때는 이 표에서 필요한 문서를 찾아 읽고 그 기준대로 만듭니다.

`v1.0` · 2026-12-02

## 처음이라면

| 문서 | 내용 |
|---|---|
| [intro.md](intro.md) | 이 시스템이 무엇인지, 원칙 4가지 |
| [getting-started.md](getting-started.md) | Figma·코드·AI에서 쓰는 법 |

## 파운데이션

모든 화면이 함께 쓰는 기본값입니다.

| 문서 | 이럴 때 읽는다 |
|---|---|
| [foundations/color.md](foundations/color.md) | 색을 고를 때. 배경, 글자, 버튼, 상태, 진단 시각화 |
| [foundations/typography.md](foundations/typography.md) | 글자 크기·굵기를 고를 때 |
| [foundations/layout.md](foundations/layout.md) | 화면 틀, 여백, 간격, 섹션 구분 |
| [foundations/radius-shadow.md](foundations/radius-shadow.md) | 모서리, 그림자, 카드에 테두리/그림자 고를 때 |
| [foundations/icon.md](foundations/icon.md) | 아이콘 세트, 크기, 모양 |
| [tokens/globals.css](tokens/globals.css) | 토큰의 실제 값 (코드) |

## 컴포넌트

화면을 만드는 부품입니다.

| 문서 | 이럴 때 읽는다 |
|---|---|
| [components/README.md](components/README.md) | 전체 목록. 어떤 부품을 쓸지 모를 때 |
| [components/button.md](components/button.md) | 행동 버튼 (CTA, 구매하기) |
| [components/chip.md](components/chip.md) | 카테고리 필터 |
| [components/badge.md](components/badge.md) | 태그, 배지, 성분 pill |
| [components/search-field.md](components/search-field.md) | 검색창 |
| [components/tabs.md](components/tabs.md) | 상단 탭 |
| [components/product-card.md](components/product-card.md) | 제품 카드, 별점 |
| [components/header.md](components/header.md) | 화면 상단 |
| [components/bottom-navigation.md](components/bottom-navigation.md) | 하단 메뉴 |
| [components/fab.md](components/fab.md) | 카메라 촬영 버튼 |
| [components/bottom-sheet.md](components/bottom-sheet.md) | 아래에서 올라오는 판 (고르기) |
| [components/dialog.md](components/dialog.md) | 가운데 팝업 (편집·확인) |
| [components/selection-button.md](components/selection-button.md) | 설문 선택지 |
| [components/shutter.md](components/shutter.md) | 카메라 촬영 버튼 |

## 레시피

부품을 화면으로 조립하는 순서입니다. 새 화면을 만들 때는 가장 가까운 레시피부터 읽습니다.

| 문서 | 이럴 때 읽는다 |
|---|---|
| [recipes/README.md](recipes/README.md) | 레시피 목록, 공통 화면 상태 (로딩 · 비었을 때 · 오류) |
| [recipes/r1-product-list.md](recipes/r1-product-list.md) | 하단 탭 메뉴 첫 화면 (홈 · AI추천 · 기록) |
| [recipes/r2-skin-diagnosis.md](recipes/r2-skin-diagnosis.md) | 설문 → 촬영 → 분석 흐름 |
| [recipes/r3-diagnosis-report.md](recipes/r3-diagnosis-report.md) | 진단 결과 같은 리포트형 화면 |
| [recipes/r4-product-compare.md](recipes/r4-product-compare.md) | 제품 고르기 → 비교 결과 |
| [recipes/r5-vanity-register.md](recipes/r5-vanity-register.md) | 촬영 → 팝업에서 등록 |

## 규칙이 없을 때

문서에 없는 색·간격·크기는 만들지 않습니다. 멈추고 사람에게 묻습니다.
