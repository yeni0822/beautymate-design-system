# R3. 진단 결과 리포트

피부 진단 결과를 보여주는 리포트형 화면입니다. 피부 상태 → 필요한 성분 → 추천 제품 순서로 근거를 이어 보여줍니다 (원칙 2).

## 언제

[R2. 피부 진단 흐름](r2-skin-diagnosis.md)에서 "결과 보기"를 눌렀을 때, 기록 화면에서 "피부 진단 & 분석 리포트"를 눌렀을 때.

## 조립 순서

| 순서 | 부품 · 섹션 | 종류 · 값 | 아래 간격 |
|---|---|---|---|
| 1 | [Header](../components/header.md) | `title` "피부 진단 분석 결과" + 공유 | `spacing/4` |
| 2 | 정보 카드 2개 | 피부 유형 · 피부 나이, 가로로 나란히 (사이 `spacing/2`) | `spacing/6` |
| 3 | 관리 필요 항목 | 섹션 제목 + 얼굴 그림(진단 시각화 색) + 범례 | `spacing/6` |
| 4 | 섹션 띠 | 화면 폭 8px `muted` | `spacing/6` |
| 5 | 피부 상태 그래프 | 섹션 제목 + 레이더 차트 + 항목별 [Badge](../components/badge.md) `level` + 우선순위 Badge `number` 순위 | `spacing/6` |
| 6 | 섹션 띠 | | `spacing/6` |
| 7 | 관리 팁 | 섹션 제목 + 체크 목록 (`Check` `icon/size-4` + `body/lg-regular`) | `spacing/6` |
| 8 | 도움이 되는 성분 | `surface` 정보 박스: 그룹마다 Badge `number` 강조 + 이름 + Badge `ingredient` 목록 | `spacing/6` |
| 9 | 추천 제품 | 섹션 제목 + [Product Card](../components/product-card.md) `list` (`info="rating"`, 틀 없음) | `spacing/8` |
| 고정 | 하단 고정 CTA | [Button](../components/button.md) `default` `lg` "추천 제품 더보기" + `ghost` `md` "다시 진단하기" | |

## 레시피 안 요소

| 요소 | 모양 |
|---|---|
| 정보 카드 | `border` 1px, `rounded-lg`, 안쪽 위아래 12 · 좌우 16. 라벨 `body/md-regular` · `foreground` → 값 `title/lg-medium` → 설명 `body/md-regular` · `muted-foreground` (사이 `spacing/4`, `spacing/2`) |
| 얼굴 그림 범례 | 16 사각(`rounded-sm`) `diagnosis-*` 색 + 부위 `body/lg-regular` + 설명 `body/md-regular` · `muted-foreground` |
| 레이더 차트 | 선·면은 `primary` 계열 옅은 톤, 축 라벨 `body/lg-medium` · `muted-foreground` |
| 도움이 되는 성분 박스 | `surface` 면, `rounded-lg`, 안쪽 16. 성분 pill은 흰 면 + 테두리 (Badge 예외) |

## 빈칸

| 빈칸 | 예 |
|---|---|
| 피부 유형 · 나이 | 복합성 피부 / T존 지성 · U존 건성 / 27세 / 실제 나이 25세 |
| 관리 필요 부위 | T존 · 볼 · 눈가 + 설명 |
| 그래프 항목과 단계 | 민감도 유지 관리, 탄력 집중 관리 … |
| 관리 팁 | 문장 3개 |
| 성분 그룹 | 수분 관리: 히알루론산 · 세라마이드 … |
| 추천 제품 | 3개 |

## 화면 상태

| 상태 | 모양 |
|---|---|
| 로딩 | 각 섹션 자리에 `accent` 블록 |
| 추천 제품이 없을 때 | 추천 제품 섹션을 숨기고 CTA는 "다시 진단하기"만 |
| 오류 | "결과를 불러오지 못했어요" + "다시 시도하기" |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 순서: 상태 → 성분 → 추천 제품 | 🔒 고정 | 원칙 2 · 완성본 메모 |
| 주제가 바뀌는 곳은 8px `muted` 띠 | 🔒 고정 | 결정 (Layout 리포트형) |
| `level`은 집중 관리만 `strong` | 🔒 고정 | 결정 (Badge) |
| 진단 시각화 색은 이 화면에서만 | 🔒 고정 | 결정 (Color) |
| 결과 값은 `muted-foreground` 이상 (`tertiary` 금지) | 🔒 고정 | 원칙 3 |
| 섹션 구성 (어떤 분석을 보여줄지) | 🔓 열림 | 진단 내용에 맞게 |

## 뼈대 코드

```tsx
<Screen>
  <Header variant="title" title="피부 진단 분석 결과" actions={[<ShareButton />]} />
  <InfoCards items={[skinType, skinAge]} />
  <Section title="관리 필요 항목"><FaceMap areas={areas} /></Section>
  <SectionBand />
  <Section title="피부 상태 그래프"><RadarChart data={scores} /></Section>
  <SectionBand />
  <Section title="관리 팁"><TipList items={tips} /></Section>
  <IngredientBox groups={ingredients} />
  <Section title="추천 제품"><ProductList variant="list" info="rating" items={recommended} /></Section>
  <BottomCTA>
    <Button>추천 제품 더보기</Button>
    <Button variant="ghost" size="md">다시 진단하기</Button>
  </BottomCTA>
</Screen>
```
