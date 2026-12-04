# Color

색은 역할 이름(Semantic 토큰)으로 고릅니다. 세이지 그린은 행동을, 피치는 눈길을 끌어야 하는 정보를 맡습니다.

## 이렇게 씁니다

- 화면에는 Semantic 토큰만 쓴다. `sage/7` 같은 Atomic 이름이나 `#697D47` 같은 값을 직접 쓰지 않는다
- 세이지(`primary`)는 누르는 것과 선택된 것에만 쓴다
- 피치는 별점, 찜, "사용중" 배지에만 쓴다. 할인율에는 쓰지 않는다
- 주의가 필요한 정보는 `warning`(레드)으로 표시한다
- 글자는 배경과의 대비 4.5:1 이상. 연회색 `tertiary`는 보조 정보(브랜드명·리뷰 수·안내 문구)와 물러난 항목(선택 안 된 하단 탭, 설문 미선택 보기)에만
- 화면 배경은 흰색이다. 요소는 선보다 **회색 면(`accent`)**으로 배경과 구분한다

---

## 토큰

### 배경

| 토큰 | 값 | 언제 쓰나 |
|---|---|---|
| `background` | #FFFFFF | **모든 화면의 배경** |
| `card` | #FFFFFF | 정보 카드, 바텀시트 판 |
| `surface` | #FAFAFA | 정보 박스 ("도움이 되는 성분") |
| `muted` | #F7F7F8 | 리포트형 화면에서 섹션을 나누는 8px 띠 |
| `accent` | #F4F4F5 | **회색 면.** 선택 안 된 칩, 제품 썸네일, 태그, 검색창, 설문 선택지, 바텀시트 핸들 |
| `overlay` | sage/1 #D7DAD2 · 80% | 사진 위 정보 pill ("수분 부족 맞춤 추천", "최근 진단일"). 사진 위에서만 쓴다 |

> **참고**
> 흰 화면 위에서 칩·검색창·태그 같은 작은 요소는 선 대신 `accent` 면으로 경계를 만듭니다. 제품 카드의 틀은 상황에 따라 다릅니다 → [Radius · Shadow의 카드 틀](radius-shadow.md#카드-틀)

### 글자

| 토큰 | 값 | 대비 | 언제 쓰나 |
|---|---|---|---|
| `foreground` | #0F0F10 | 19.16 | 제목, 본문, 제품명 |
| `muted-foreground` | #70737C | 4.74 | 가격, 할인율, 결과 값 라벨("매우 적합", "없음"), 보조 설명 |
| `tertiary` | #989BA2 | 2.78 | 보조 정보: 브랜드명, 리뷰 수, 입력창 안내 문구 / 물러난 항목: 선택 안 된 하단 탭, 설문 미선택 보기, 찜 하트(선 상태), 검색어 지우기 |

> **주의**
> `tertiary`는 대비가 4.5에 못 미칩니다. 사용자가 읽고 판단해야 하는 결과 값에는 쓰지 않습니다.

### 행동 · 세이지

| 토큰 | 값 | 언제 쓰나 |
|---|---|---|
| `primary` | #697D47 | 채움 버튼(CTA, 구매하기), 하단 탭 활성, FAB, 진행 바, 촬영 단계 체크, 점수 막대, 번호 배지, 선택된 선택지·카드 테두리, 로고 |
| `primary-foreground` | #FFFFFF | `primary` 위 글자·아이콘 |
| `primary-hover` | #57673B | 버튼 hover (웹) |
| `primary-pressed` | #424D2F | 버튼 눌림 |
| `primary-text` | #57673B | 흰·회색 면 위 세이지 글자: 선택 안 된 칩, 선택된 선택지 글자 |
| `selected` | #57673B | 선택된 칩 배경 |
| `selected-foreground` | #FFFFFF | 선택된 칩 글자 |
| `secondary` | #C4CBBA | "집중 관리" 같은 강조 태그 배경 |
| `secondary-foreground` | #0F0F10 | `secondary` 위 글자 |

### 정보 강조 · 피치

| 토큰 | 값 | 언제 쓰나 |
|---|---|---|
| `highlight` | #F3AE66 | "사용중" 배지 배경 |
| `highlight-foreground` | #0F0F10 | "사용중" 배지 글자 |
| `rating` | #EE9131 | 별점 아이콘. 비교 결과 화면에서는 별점 숫자도 |
| `favorite` | #EE9131 | 찜 하트 (눌렀을 때) |

> **주의**
> 별점 숫자는 화면에 따라 다릅니다. **제품 카드에서는 `foreground`**, **비교 결과 화면에서는 `rating`**입니다. 비교 결과는 항목마다 답을 보여주는 화면이라 결과 값을 강조합니다. `rating` 숫자는 대비 2.41이지만 이 화면에 한해 의도적으로 허용합니다.

### 상태

| 토큰 | 값 | 언제 쓰나 |
|---|---|---|
| `success` | #697D47 | 비교 결과에서 더 적합한 쪽 점수 ("92점") |
| `warning` | #DD2C2C | 알레르기 유발 성분 등 구매 전에 알아야 할 주의 정보 |
| `destructive` | #DD2C2C | shadcn 컴포넌트용 이름. `warning`과 같은 값 |

### 비활성

| 토큰 | 값 | 언제 쓰나 |
|---|---|---|
| `disabled` | #C2C4C8 | 비활성 버튼 배경 |
| `disabled-foreground` | #FFFFFF | 비활성 버튼 글자 |

### 선

| 토큰 | 값 | 언제 쓰나 |
|---|---|---|
| `border` | #DBDCDF | 정보 카드("피부 유형"), 성분 pill |
| `border-subtle` | #F4F4F5 | 하단 고정 영역·하단 내비게이션 위 선, 점수 막대 바탕 |
| `ring` | #9AAF78 | 키보드 포커스 표시 (웹) |

### 진단 결과 시각화 전용

| 토큰 | 값 | 언제 쓰나 |
|---|---|---|
| `diagnosis-tzone` | #DCE9F9 | 얼굴 그림의 T존 영역, 범례 |
| `diagnosis-cheek` | #D1EBD9 | 볼 영역, 범례 |
| `diagnosis-eye` | #DED3F8 | 눈가 영역, 범례 |

> **주의**
> 진단 시각화 색은 피부 진단 결과 화면에서만 씁니다. 다른 화면의 배경이나 태그에 쓰지 않습니다.

---

## Atomic 팔레트

Semantic 토큰이 참조하는 원재료입니다. 화면에 직접 쓰지 않습니다.

| 계열 | 단계 |
|---|---|
| sage | 0 #E5E7E3 · 1 #D7DAD2 · 2 #C4CBBA · 3 #B4BFA3 · 4 #A7B68E · 5 #9AAF78 · 6 #869F5C · **7 #697D47** · 8 #57673B · 9 #424D2F · 10 #323925 |
| peach | 0 #F5F3F1 · 1 #F2EDE7 · 2 #F2E5D7 · 3 #F5DEC5 · 4 #F7C997 · 5 #F3AE66 · 6 #EE9131 |
| gray | 0 #FFFFFF · 1 #FAFAFA · 2 #F7F7F8 · 3 #F4F4F5 · 4 #EAEBEC · 5 #DBDCDF · 6 #C2C4C8 · 7 #989BA2 · 8 #70737C · 9 #36383E · 10 #0F0F10 |
| red | 6 #DD2C2C |
| blue · green · purple | blue/1 #DCE9F9 · green/1 #D1EBD9 · purple/1 #DED3F8 |

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 피치로 버튼을 만든다 | 버튼은 `primary` |
| 할인율을 피치로 쓴다 | 할인율은 `muted-foreground` SemiBold |
| 결과 값("없음", "매우 적합")에 `tertiary` | `muted-foreground` |
| 주의 정보를 피치로 표시한다 | `warning` |
| 비슷한 회색을 새로 만든다 | 가장 가까운 기존 토큰 |
| 요소를 구분하려고 화면 전체를 회색으로 | 화면은 흰색, 요소에 `accent` 면 |
| 화면 상단에 장식 그라데이션 | 쓰지 않는다 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| `primary` #6F844B | #697D47 (흰 글자 대비 4.14 → 4.54) |
| "향료 1종" #F72C2C (직접 입력) | `warning` #DD2C2C (대비 3.92 → 4.70) |
| 별점 숫자 (제품 카드) 주황 | `foreground` |
| "매우 적합", "없음" `tertiary` | `muted-foreground` |
| "사용중" 배지 흰 글자 | `highlight-foreground` (검정) |
| 얼굴 부위 색 (직접 입력) | `diagnosis-*` 토큰 |
| 직접 입력 회색 #A1A0A0 · #6D6D6D · #E8E8E8 · #000000 · #2B2D2F · #212225 | `tertiary` · `muted-foreground` · `border` · `foreground` |
| FAB 배경 #708D47 | `primary` |
| 홈·비교 결과 화면 배경 회색 #F7F7F8 | `background` (흰색) |
| 홈·비교 결과 상단 세이지 그라데이션 | 삭제 |
| 선택 안 된 칩 흰 배경 + sage/9 글자 | `accent` 면 + `primary-text` (sage/8) |
| "리날룰" 등 성분 이름 `tertiary` | `muted-foreground` |
| 사진 위 pill 연세이지 70% (직접 입력), "최근 진단일" 글자 #4E4E4E | `overlay` (80%), `primary-text` |
| "사용중" 피치 70% 투명 + 흰 글자 | `highlight` (투명 없음) + `highlight-foreground` |
| 비활성 버튼 배경 `border/strong` | `disabled` |
