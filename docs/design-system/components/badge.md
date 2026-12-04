# Badge

정보를 붙이는 작은 라벨입니다. 누를 수 없습니다. 제품의 특징, 관리 단계, 상태, 성분, 순서를 짧게 보여줍니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 누를 수 없다. 누르면 무언가 바뀌는 것은 [Chip](chip.md)
- 종류(variant)는 6가지. 쓰임에 맞는 하나를 고른다
- `tag` · `status`는 3자 이내, 제품 카드의 `tag`는 최대 2개
- 내용이 없으면 배지를 숨긴다. 빈 배지는 만들지 않는다
- 색·크기·모서리는 파운데이션 토큰으로만 쓴다

## 베이스

```bash
npx shadcn@latest add badge
```

---

## 종류

| variant | 언제 쓰나 | 사용처 |
|---|---|---|
| `tag` | 제품의 특징 | 제품 카드 효능 태그 (수분, 모공, 진정) |
| `level` | 단계·정도. 강조할 단계만 `strong` | 레이더 차트 집중 관리 / 유지 관리 / 예방 관리 |
| `status` | 상태 알림. 이미지·배너 위에도 올라간다 | 사용중, NEW |
| `overlay` | 사진 위에서 정보를 보여줄 때. 아이콘을 넣을 수 있다 | 수분 부족 맞춤 추천, 최근 진단일 |
| `ingredient` | 성분 이름 | 도움이 되는 성분 (히알루론산, 세라마이드) |
| `number` | 순서·순위 | 성분 그룹 번호, 관리 우선순위 |

## 모양

| variant | 면 | 글자 | 높이 | 모서리 | 안쪽 (세로 · 좌우) |
|---|---|---|---|---|---|
| `tag` | `accent` | `muted-foreground` · `caption/sm-regular` | 18 | `rounded-sm` | `spacing/0-5` · `spacing/2` |
| `level` 기본 | `accent` | `foreground` · `caption/md-medium` | 26 | `rounded-sm` | `spacing/1` · `spacing/2` |
| `level` `strong` | `secondary` | `secondary-foreground` · `caption/md-medium` | 26 | `rounded-sm` | `spacing/1` · `spacing/2` |
| `status` 사용중 | `highlight` | `highlight-foreground` · `caption/sm-regular` | 18 | `rounded-sm` | `spacing/0-5` · `spacing/2` |
| `status` NEW | `primary` | `primary-foreground` · `caption/sm-medium` | 18 | `rounded-sm` | `spacing/0-5` · `spacing/1-5` |
| `overlay` | `overlay` | `primary-text` · `caption/md-medium` | 28 | `rounded-lg` | `spacing/1-5` · `spacing/3` |
| `ingredient` | `background` + `border` 테두리 | `muted-foreground` · `caption/md-regular` | 28 | `rounded-3xl` | `spacing/1-5` · `spacing/3` |
| `number` 강조 | `primary` | `primary-foreground` · `caption/md-bold` | 20 × 20 | `rounded-full` | — |
| `number` 순위 | `muted-foreground` | `primary-foreground` · `body/lg-semibold` | 24 × 24 | `rounded-full` | — |

`overlay`의 아이콘은 글자 왼쪽, `icon/size-4` (16), 글자와 사이 `spacing/1-5`.

## 상황

### 상태

배지는 누를 수 없어서 눌림·비활성 상태가 없습니다. 대신 **강조 단계**가 있습니다.

| 강조 | 쓰는 variant |
|---|---|
| 강조 | `level` `strong`, `number` 강조, `status` NEW |
| 기본 | 나머지 |

### 내용

| 상황 | 규칙 |
|---|---|
| 글자가 길 때 | `tag` · `status` **3자 이내**. 넘으면 문구를 줄인다. `level` 4자 ("집중 관리"), 좁으면 두 줄. `overlay` 한 줄 12자까지. `ingredient`는 자르지 않는다 (성분명은 정확해야 한다) |
| 개수가 많을 때 | 제품 카드의 `tag`는 **최대 2개**. `ingredient`는 줄바꿈해서 모두 보여준다 (사이 `spacing/2`) |
| 내용이 없을 때 | 배지를 숨긴다 |
| 숫자가 10 이상 | `number`는 9까지만 쓴다. 10개가 넘는 순위는 배지 대신 글자로 |

### 놓이는 곳

| 배경 | 쓸 수 있는 variant | 규칙 |
|---|---|---|
| 흰 화면 | `tag` · `level` · `number` | 기본 |
| 회색 박스 (`surface`) 안 | `ingredient` · `number` | 회색 면이 구분되지 않아서 `ingredient`는 흰 면 + 테두리 |
| 제품 이미지 위 | `status` 사용중 | `compact` 제품 카드의 이미지 **오른쪽 아래** (안쪽 여백 `spacing/1`). 완성본 위치 그대로 |
| 사진 위 | `overlay` | 사진 왼쪽 위 |
| 어두운 배너 위 | `status` NEW | 제목 오른쪽 |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 누를 수 없다. 누르는 것은 Chip | 🔒 고정 | 결정 |
| 색·글자·모서리는 위 표의 토큰만 | 🔒 고정 | 결정 (원칙 4, 직접 입력 값 통일) |
| `tag` · `status` 3자 이내, 카드의 `tag` 최대 2개 | 🔒 고정 | 결정 |
| 피치(`highlight`)는 "사용중"에만 | 🔒 고정 | 결정 (원칙 1) |
| bold는 `number`에만 | 🔒 고정 | 결정 (Typography) |
| `level`은 강조할 단계만 `strong` | 🔒 고정 | 완성본 레이더 차트 |
| 회색 박스 안 `ingredient`는 흰 면 + 테두리 | 🔒 고정 | 완성본 · 예외 |
| `overlay`에 아이콘 넣기 | 🔓 열림 | 완성본. 넣으면 16, 글자 왼쪽 |
| `number` 순위 색 | 🔓 열림 | 완성본. 순서만 알리면 `muted-foreground`, 강조가 필요하면 `primary` |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `variant` | `tag` · `level` · `status` · `overlay` · `ingredient` · `number` | `tag` | 종류 |
| `tone` | `default` · `strong` | `default` | `level` · `number`의 강조 |
| `status` | `in-use` · `new` | — | `status`의 종류 |
| `icon` | Phosphor 아이콘 | 없음 | `overlay`에서만. 글자 왼쪽 |
| children | string · number | 필수 | 보이는 글자 |

```tsx
<Badge variant="tag">수분</Badge>
<Badge variant="level" tone="strong">집중 관리</Badge>
<Badge variant="status" status="in-use">사용중</Badge>
<Badge variant="overlay" icon={<Drop weight="fill" />}>수분 부족 맞춤 추천</Badge>
<Badge variant="number" tone="strong">1</Badge>
```

## 토큰

`accent` · `secondary` · `secondary-foreground` · `highlight` · `highlight-foreground` · `primary` · `primary-foreground` · `overlay` · `primary-text` · `background` · `border` · `foreground` · `muted-foreground` · `radius/sm` · `radius/lg` · `radius/3xl` · `radius/full` · `caption/sm-regular` · `caption/sm-medium` · `caption/md-medium` · `caption/md-regular` · `caption/md-bold` · `body/lg-semibold` · `icon/size-4`

## 접근성

- 배지는 장식이 아니라 정보다. 화면 읽기 프로그램이 읽을 수 있게 글자로 둔다 (이미지로 만들지 않는다)
- `number`가 순서를 뜻하면 목록(`ol`)으로 감싼다
- `overlay` 아이콘은 장식이므로 `aria-hidden`

## 같이 쓰는 부품

- [Product Card](product-card.md): `tag`, `status` 사용중
- [Chip](chip.md): 누르는 것은 칩, 보여주기만 하는 것은 배지
- 진단 결과 화면: `level`, `number`, `ingredient`

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 배지를 눌러서 화면을 바꾼다 | Chip이나 Button |
| 피치 면에 흰 글자 | `highlight` + 검정 글자 |
| 반투명 면을 사진 밖에서 | `overlay`는 사진 위에서만 |
| 카드에 태그 3개 이상 | 최대 2개 |
| 13px, 모서리 6 같은 직접 입력 값 | 표의 토큰 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 태그·사용중 위아래 안쪽 3 | 2 |
| 사용중 피치 70% + 흰 글자 | `highlight` + 검정 글자 |
| NEW Bold, 모서리 6 | Medium, 4 |
| 관리 단계 글자 13 | 12 |
| 사진 위 pill 연세이지 70%, 글자 #4E4E4E · 10 | `overlay` 80%, `primary-text` · 12 |
| 성분 pill 글자 13 #6D6D6D, 테두리 #E8E8E8, 모서리 20 | 12 `muted-foreground`, `border`, 24 |
| 성분 그룹 번호 18 | 20 |

## 출처

Figma 컴포넌트 페이지: `Tap/Frame 1707487137`, `Label`, `chip`
완성본: 홈 배너, 상황&성분별 추천, 기록, 결과 페이지
