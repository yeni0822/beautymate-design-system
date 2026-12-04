# R2. 피부 진단 흐름

설문 → 얼굴 촬영 → 분석으로 이어지는 단계 흐름입니다. 끝나면 [R3. 진단 결과 리포트](r3-diagnosis-report.md)로 넘어갑니다.

## 언제

FAB 촬영 메뉴에서 "얼굴"을 고르거나, 홈 배너 "피부 진단 시작하기"를 눌렀을 때.

## 흐름

| 단계 | 화면 | 배경 |
|---|---|---|
| 1 | 기본 정보 · 피부 상태 자가 평가 (설문) | 흰색 |
| 2 | 얼굴 촬영 (얼굴 정렬 → 얼굴 촬영 → 촬영 확인) | 검정 |
| 3 | 분석 중 → 분석 완료 | 검정 |
| 4 | R3 결과 리포트 | 흰색 |

흐름 안에서는 [Bottom Navigation](../components/bottom-navigation.md)과 [FAB](../components/fab.md)을 숨깁니다.

## 조립 순서

### 1. 설문

| 순서 | 부품 | 종류 · 값 | 아래 간격 |
|---|---|---|---|
| 1 | [Header](../components/header.md) | `back`, 타이틀 "피부 상태 자가 평가" | `spacing/2` |
| 2 | 진행 바 | 아래 "레시피 안 요소" | `spacing/6` |
| 3 | 질문 묶음 | 질문 번호 + 질문 + [Selection Button](../components/selection-button.md) 목록 | `spacing/8` |
| 4 | 3을 질문 수만큼 반복 | | |
| 고정 | 하단 고정 CTA | [Button](../components/button.md) `default` `lg` "다음으로". 모든 질문에 답하기 전에는 비활성 | |

### 2. 얼굴 촬영

| 순서 | 부품 | 종류 · 값 |
|---|---|---|
| 1 | [Header](../components/header.md) | `back` + `inverse` |
| 2 | 촬영 단계 표시 | 아래 "레시피 안 요소" |
| 3 | 안내 제목 · 설명 | `title/md-semibold` · `body/md-regular`, 흰색, 가운데 |
| 4 | 카메라 화면 + 얼굴 가이드 선 | 화면 가운데 |
| 5 | 촬영 가이드 문구 | 아래 "레시피 안 요소" |
| 고정 | [Shutter](../components/shutter.md) | 하단 가운데. 얼굴이 가이드 밖이면 비활성. 앨범 썸네일 없음 |

### 3. 분석 중 · 완료

| 순서 | 부품 | 종류 · 값 |
|---|---|---|
| 1 | Header `back` + `inverse`, 촬영 단계 표시 (모두 완료) | |
| 2 | 상태 제목 · 설명 | "분석 중" → "분석 완료", 흰색 가운데 |
| 3 | 촬영한 얼굴 + 분석 선 | |
| 고정 | 하단 CTA | 분석 중: 없음 / 완료: Button `default` `lg` "결과 보기" |

## 레시피 안 요소

| 요소 | 모양 |
|---|---|
| 진행 바 | 높이 8, 바탕 `accent`, 채움 `primary`, `rounded-full`, 좌우 16. 채움 = 지금 단계 / 전체 단계 |
| 촬영 단계 표시 | 단계 3개를 선으로 잇는다. 완료 = `primary` 원 + 흰 `Check` (`icon/size-6`), 진행 중 = 숫자 번호, 아래 라벨 `caption/md-regular` 흰색 |
| 촬영 가이드 문구 | 화면 폭 띠, `overlay` 면, `WarningCircle` `icon/size-4` + `body/md-medium` · `primary-text`. 예: "얼굴을 가이드 안에 맞춰주세요" |

## 빈칸

| 빈칸 | 예 |
|---|---|
| 질문과 보기 | "메이크업 후 2~3시간이 지난 피부 상태" / 건조하고 푸석하다 … |
| 촬영 단계 라벨 | 얼굴 정렬 · 얼굴 촬영 · 촬영 확인 |
| 가이드 문구 | "얼굴을 가이드 안에 맞춰주세요" |

## 화면 상태

| 상태 | 모양 |
|---|---|
| 분석 중 | 상태 제목 "분석 중", CTA 없음. 뒤로가기를 누르면 [Dialog](../components/dialog.md) `alert` "분석을 그만할까요?" |
| 촬영 실패 (얼굴 인식 안 됨) | 가이드 문구를 "얼굴이 잘 보이지 않아요. 밝은 곳에서 다시 찍어주세요"로 바꾸고 Shutter 비활성 |
| 분석 오류 | 상태 제목 "분석하지 못했어요" + Button `default` `lg` "다시 촬영하기" |
| 설문 중간에 나가기 | Dialog `alert` "진단을 그만할까요?" |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 흐름 안에서는 하단 탭 · FAB 숨김 | 🔒 고정 | 완성본 |
| 설문은 "다음으로"로 넘어간다 (자동 넘김 없음) | 🔒 고정 | 결정 (Selection Button) |
| 촬영 · 분석 화면은 검정 배경 + `inverse` 헤더 | 🔒 고정 | 완성본 |
| 분석 중에는 CTA 없음 | 🔒 고정 | 완성본 |
| 중간에 나가면 확인 | 🔒 고정 | 대비 |
| 질문 수 · 촬영 단계 수 | 🔓 열림 | 진단 방식에 맞게 |

## 뼈대 코드

```tsx
<Screen>
  <Header variant="back" title="피부 상태 자가 평가" onBack={confirmExit} />
  <ProgressBar value={step} max={total} />
  {questions.map((q, i) => (
    <Question key={q.id} number={i + 1} title={q.title}>
      <SelectionGroup value={answers[q.id]} onValueChange={(v) => answer(q.id, v)}>
        {q.options.map((o) => <SelectionButton key={o.value} value={o.value}>{o.label}</SelectionButton>)}
      </SelectionGroup>
    </Question>
  ))}
  <BottomCTA><Button disabled={!allAnswered}>다음으로</Button></BottomCTA>
</Screen>
```
