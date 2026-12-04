# Recipes

부품 여러 개를 화면으로 조립하는 순서입니다. 컴포넌트 문서가 "부품 하나를 어떻게 쓰나"라면, 레시피는 "이 화면은 위에서부터 무엇을 어떤 간격으로 놓나"입니다. 빈칸만 채우면 화면이 됩니다.

`확정` · 2026-12-04

## 목록

| 레시피 | 조립하는 부품 | 화면 |
|---|---|---|
| [R1. 제품 목록 화면](r1-product-list.md) | Header · Tabs · Chip · Product Card · FAB · Bottom Navigation | 홈, AI추천, 기록 |
| [R2. 피부 진단 흐름](r2-skin-diagnosis.md) | Header · Selection Button · Button · Shutter | 설문 → 촬영 → 분석 |
| [R3. 진단 결과 리포트](r3-diagnosis-report.md) | Header · Badge · Product Card · Button | 피부 진단 분석 결과 |
| [R4. 제품 비교](r4-product-compare.md) | Bottom Sheet · Search Field · Chip · Product Card · Badge · Button | 비교할 제품 선택 → 비교 결과 |
| [R5. 화장대 등록](r5-vanity-register.md) | FAB · Header · Shutter · Dialog · Search Field · Product Card | 화장대 촬영 → 등록 |

## 문서 틀

```
# 레시피 이름
한 줄: 어떤 화면을 만드는가
## 언제
## 조립 순서     위에서 아래로: 부품 · 종류 · 사이 간격
## 빈칸          화면마다 바꿔 채울 것
## 화면 상태     로딩 · 비었을 때 · 오류
## 레시피 안 요소  이 레시피에서만 쓰는 작은 요소 (컴포넌트로 만들지 않음)
## 규칙          🔒 고정 / 🔓 열림 + 근거
## 뼈대 코드
```

## 공통 화면 상태

모든 레시피가 같은 방식을 씁니다. 레시피마다 문구와 위치만 다릅니다.

| 상태 | 모양 |
|---|---|
| 로딩 | 내용 자리에 같은 크기의 `accent` 면 블록(스켈레톤). 헤더·탭·하단 탭은 그대로 |
| 비었을 때 | 내용 자리 가운데에 안내 문장(`body/lg-medium` · `foreground`) + 보조 문장(`body/md-regular` · `muted-foreground`) + 다음 행동 버튼(Button `default` `md` 또는 `ghost`) |
| 오류 | 비었을 때와 같은 배치. 문장은 무엇이 안 됐는지 + 어떻게 하면 되는지, 버튼은 "다시 시도하기" |

## 레시피 안 요소 → 컴포넌트로 올리는 기준

레시피 안에서만 정의한 요소가 **두 개 이상의 레시피**에서 반복되면 컴포넌트로 올립니다.
