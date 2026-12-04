# Typography

글꼴은 Pretendard 하나입니다. 스타일 이름은 `역할/크기-굵기`이고, 크기·행간·굵기는 스타일로만 고릅니다.

## 이렇게 씁니다

- 본문은 `body/lg-regular`, 목록·보조 설명은 `body/md-regular`
- 화면 큰 제목은 `title/lg-semibold`, 섹션 제목은 `title/md-semibold`
- 굵기는 regular 400 · medium 500 · semibold 600 세 가지. bold 700은 번호 배지에만 쓴다
- 여러 줄 글은 단어 단위로 줄을 바꾼다 (`word-break: keep-all`). 자간은 0
- 가격·점수처럼 숫자가 줄 맞춰 보여야 하는 곳은 고정폭 숫자 (`tabular-nums`)
- 크기·행간을 직접 입력하지 않는다

## 이름 읽는 법

| Figma 스타일 | 코드 클래스 |
|---|---|
| `title/md-semibold` | `text-title-md-semibold` |
| `body/md-regular` | `text-body-md-regular` |

`/`가 `-`로 바뀌는 것만 다릅니다. 코드 클래스 하나에 크기·행간·굵기가 모두 들어 있습니다.

---

## 스타일

| 스타일 | 크기 / 행간 · 굵기 | 사용처 |
|---|---|---|
| `title/xl-semibold` | 24 / 32 · 600 | 설문 번호 "Q1." |
| `title/lg-semibold` | 20 / 28 · 600 | 화면 큰 제목: 인사말, 설문 질문 |
| `title/lg-medium` | 20 / 28 · 500 | 결과 값: "복합성 피부", "27세" / 왼쪽 정렬 헤더 타이틀: "피부 진단 분석 결과" |
| `title/md-semibold` | 18 / 24 · 600 | 섹션 제목: "맞춤 추천", "관리 필요 항목" |
| `title/md-medium` | 18 / 24 · 500 | 가운데 정렬 헤더 타이틀: "제품 비교하기", "화장대 제품 등록" |
| `body/xl-medium` | 18 / 24 · 500 | 큰 버튼 라벨 (CTA: "비교하기(1/2)", "추천 제품 더보기") |
| `body/lg-semibold` | 16 / 24 · 600 | 강조 본문 |
| `body/lg-medium` | 16 / 24 · 500 | 설문 선택지, 레이더 차트 항목명 |
| `body/lg-regular` | 16 / 24 · 400 | 본문, 목록, 관리 팁, 범례 |
| `body/md-semibold` | 14 / 22 · 600 | 가격, 선택된 칩 |
| `body/md-medium` | 14 / 22 · 500 | 제품명, 비교 항목 이름 |
| `body/md-regular` | 14 / 22 · 400 | 브랜드명, 리뷰 수, 보조 설명, 선택 안 된 칩, 작은 버튼 라벨("구매하기") |
| `caption/md-bold` | 12 / 18 · 700 | 번호 배지 (bold를 쓰는 유일한 스타일) |
| `caption/md-semibold` | 12 / 18 · 600 | 하단 탭 라벨 (선택됨) |
| `caption/md-medium` | 12 / 18 · 500 | 태그 ("집중 관리") |
| `caption/md-regular` | 12 / 18 · 400 | 성분 pill, 하단 탭 라벨 (선택 안 됨), 별점 숫자·리뷰 수 |
| `caption/sm-medium` | 10 / 14 · 500 | NEW 배지 |
| `caption/sm-regular` | 10 / 14 · 400 | 카드 효능 태그 |

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 15px, 13px처럼 표에 없는 크기 | 표의 스타일 중 가장 가까운 것 |
| 같은 역할인데 화면마다 다른 굵기 (섹션 제목 Medium/SemiBold 혼용) | 역할마다 정해진 스타일 하나 |
| bold를 강조용으로 쓴다 | 강조는 semibold. bold는 번호 배지 전용 |
| 행간을 "자동"으로 둔다 | 스타일의 고정 행간 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 설문 선택지 15px | 16px (`body/lg-medium`) |
| 레이더 태그·성분 pill 13px | 12px (`caption/md`) |
| 섹션 제목 SemiBold·Medium 혼용 | SemiBold |
| 행간 "자동"·1.35배 혼용 | 스타일의 고정 행간 |
| 기존 22/30 스타일 | 삭제 (완성본에서 사용 안 함) |
