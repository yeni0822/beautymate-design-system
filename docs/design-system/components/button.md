# Button

사용자가 행동을 실행하는 요소입니다. 비교, 구매, 진단 시작처럼 다음 단계로 넘어갈 때 씁니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 주요 행동은 `default`, 어두운 사진 위에서는 `inverse`, 보조 행동은 `ghost`
- 주요 CTA는 한 화면에 1개. 보조 행동은 그 아래 `ghost` 1개까지
- 버튼은 들어 있는 영역의 폭을 채운다. `ghost`만 글자 폭
- 라벨은 "~하기 / ~보기"로 끝내고 마침표를 찍지 않는다
- 화면에 그려지지 않은 조합도 아래 표의 규칙을 그대로 따른다

## 베이스

```bash
npx shadcn@latest add button
```

---

## 종류 (variant)

| variant | 모양 | 언제 쓰나 | 완성본 · 컴포넌트 페이지 |
|---|---|---|---|
| `default` | `primary` 채움, 흰 글자 | 다음 단계로 가는 주요 행동 | 비교하기(1/2), 추천 제품 더보기, 결과 보기, 등록완료, 구매하기 |
| `inverse` | 흰 배경, `primary` 글자 | 어두운 사진·배너 위의 주요 행동. 세이지 채움이 사진에 묻힐 때 | 피부 진단 시작하기 → |
| `ghost` | 배경 없음, `muted-foreground` 글자 | 주요 행동 옆의 보조 행동, 되돌아가는 행동 | 다시 진단하기 |

## 크기 (size)

| size | 높이 | 글자 | 모서리 | 좌우 안쪽 | 언제 쓰나 |
|---|---|---|---|---|---|
| `lg` | 48 | `body/xl-medium` | `rounded-lg` | `spacing/4` | 하단 고정 CTA |
| `md` | 44 | `body/md-medium` | `rounded-lg` | `spacing/4` | 화면·배너 안의 버튼, 글자 버튼 |
| `sm` | 32 | `body/md-regular` | `rounded-sm` | `spacing/2-5` | 카드 안 버튼 |

> **주의**
> `sm`은 높이가 32라 터치 기준 44보다 작습니다. 보이는 크기는 32로 두고 **누르는 영역만 44로** 넓힙니다.

### 쓸 수 있는 조합

| | `lg` | `md` | `sm` |
|---|---|---|---|
| `default` | ✅ 하단 CTA | ✅ 화면 안 버튼 | ✅ 카드 안 구매하기 |
| `inverse` | ✅ 어두운 화면의 하단 CTA | ✅ 배너 버튼 | — |
| `ghost` | — | ✅ CTA 아래 보조 행동 | ✅ "비교 내역 >" 같은 작은 글자 버튼 |

`—`는 쓰지 않는 조합입니다.

## 상태

모든 variant가 같은 4가지 상태를 가집니다.

| 상태 | `default` | `inverse` | `ghost` |
|---|---|---|---|
| 기본 | 배경 `primary` · 글자 `primary-foreground` | 배경 `background` · 글자 `primary` | 글자 `muted-foreground` |
| 눌림 | 배경 `primary-pressed` | 배경 `accent` | 배경 `accent` (`rounded-lg`) |
| 비활성 | 배경 `disabled` · 글자 `disabled-foreground` | 배경 `background` · 글자 `disabled` | 글자 `disabled` |
| 로딩 | 라벨 자리에 스피너 (`primary-foreground`) | 스피너 (`primary`) | 스피너 (`muted-foreground`) |

- **비활성:** 조건이 안 채워졌을 때. 라벨에 진행 상태를 보여준다 → "비교하기(1/2)"
- **로딩:** 누른 뒤 결과를 기다릴 때. 버튼 폭은 그대로 두고 라벨 자리에 스피너만 보여준다. 로딩 중에는 다시 누를 수 없다
- hover는 웹에서만 `primary-hover`

## 아이콘

| 규칙 | 값 |
|---|---|
| 위치 | 글자 **오른쪽**에만. 다른 화면으로 이동할 때의 화살표 |
| 아이콘 | `ArrowRight` 또는 `CaretRight` |
| 크기 | `icon/size-4` (16) |
| 글자와 사이 | `spacing/1-5` (6) |
| 색 | 글자색과 같다 |

## 배치

### 하단 고정 CTA 영역

| 항목 | 값 |
|---|---|
| 배경 | `background`, 위쪽 1px `border-subtle` 선 |
| 안쪽 | 위 `spacing/3` (12), 좌우 `spacing/4` (16) |
| 아래 | 홈 인디케이터 영역 34 |
| 보조 행동 | CTA 아래 `ghost` `md`, 사이 `spacing/3` |

### 개수

- 주요 CTA는 한 화면에 1개
- 비교 결과의 "구매하기"처럼 **같은 역할의 버튼이 나란히 반복**되면 예외로 여러 개 둔다

## 문구

| 규칙 | ✅ | ❌ |
|---|---|---|
| "~하기 / ~보기"로 끝낸다 | 비교하기, 결과 보기 | 비교, 확인 |
| 진행 상태는 괄호에 숫자로 | 비교하기(1/2) | 비교하기 1개 선택됨 |
| 마침표를 찍지 않는다 | 등록완료 | 등록완료. |
| 한 줄에 들어가게 | 추천 제품 더보기 | 추천받은 제품을 더 자세히 보러 가기 |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 주요 행동은 `default`(세이지). 피치 버튼은 없다 | 🔒 고정 | 결정 (원칙 1) |
| 주요 CTA는 한 화면에 1개, 보조는 `ghost` 1개까지 | 🔒 고정 | 완성본 결과 페이지 |
| 같은 역할이 나란히 반복되면 여러 개 허용 | 🔒 고정 | 완성본 비교 결과 "구매하기" |
| 모든 variant는 기본·눌림·비활성·로딩 4가지 상태 | 🔒 고정 | 대비 (원칙 4) |
| 조건이 안 채워지면 비활성 + 라벨에 진행 상태 | 🔒 고정 | 완성본 "비교하기(1/2)" |
| 아이콘은 글자 오른쪽 화살표만 | 🔒 고정 | 컴포넌트 페이지 `CTA Button` |
| 어두운 사진 위에서는 `inverse` | 🔓 열림 | 컴포넌트 페이지. 사진이 밝으면 `default`도 가능, 보고한다 |
| 라벨 "~하기 / ~보기" | 🔓 열림 | 완성본. "등록완료"처럼 완료형은 허용 |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `variant` | `default` · `inverse` · `ghost` | `default` | 모양 |
| `size` | `lg` · `md` · `sm` | `lg` | 크기 |
| `disabled` | boolean | `false` | 비활성 |
| `aria-busy` | boolean | `false` | 로딩. 라벨 자리에 스피너 |
| children | string (+ 오른쪽 아이콘) | 필수 | 보이는 글자이자 접근성 이름 |

## 같이 쓰는 부품

- [Product Card](product-card.md): 비교 결과 카드 안 `default` `sm` "구매하기"
- [Bottom Sheet](bottom-sheet.md): 시트 하단 고정 CTA
- 배너: 어두운 사진 위 `inverse` `md`

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 피치색 버튼 | 버튼은 `default`(세이지) |
| 한 화면에 `default` CTA 2개 | 하나는 `ghost`로 |
| 비활성인데 눌리게 둔다 | `disabled` 상태로 막는다 |
| 어두운 사진 위에 `default` | `inverse` |
| 글자 왼쪽에 아이콘 | 아이콘은 오른쪽 화살표만 |
| 보조 행동 글자에 `tertiary` | `muted-foreground` (대비 4.74) |

## 접근성

- 로딩 중에는 `aria-busy="true"`
- 화살표 아이콘은 장식이므로 `aria-hidden`
- 비활성 버튼은 `disabled` 속성으로 막는다 (색만 바꾸지 않는다)

## 토큰

`primary` · `primary-foreground` · `primary-pressed` · `primary-hover` · `background` · `accent` · `muted-foreground` · `disabled` · `disabled-foreground` · `border-subtle` · `radius/lg` · `radius/sm` · `spacing/2-5` · `spacing/3` · `spacing/4` · `spacing/1-5` · `icon/size-4` · `body/xl-medium` · `body/md-medium` · `body/md-regular`

## 코드

shadcn `components/ui/button.tsx`의 `buttonVariants`를 아래처럼 바꿉니다.

```tsx
const buttonVariants = cva(
  "inline-flex items-center justify-center gap-1.5 whitespace-nowrap transition-colors " +
    "disabled:pointer-events-none aria-busy:pointer-events-none " +
    "[&_svg]:size-4 [&_svg]:shrink-0",
  {
    variants: {
      variant: {
        default:
          "bg-primary text-primary-foreground hover:bg-primary-hover active:bg-primary-pressed " +
          "disabled:bg-disabled disabled:text-disabled-foreground",
        inverse:
          "bg-background text-primary active:bg-accent disabled:text-disabled",
        ghost:
          "text-muted-foreground active:bg-accent disabled:text-disabled",
      },
      size: {
        lg: "h-12 w-full rounded-lg px-4 text-body-xl-medium",
        md: "h-11 rounded-lg px-4 text-body-md-medium",
        sm: "h-8 rounded-sm px-2.5 text-body-md-regular",
      },
    },
    compoundVariants: [
      { variant: ["default", "inverse"], size: "md", className: "w-full" },
      { variant: "default", size: "sm", className: "w-full" },
    ],
    defaultVariants: { variant: "default", size: "lg" },
  }
);
```

shadcn 기본에서 바뀌는 것: 모서리 `rounded-md` → `rounded-lg`/`rounded-sm`, 그림자 제거, hover·눌림을 토큰으로, 비활성을 투명도 대신 `disabled` 채움으로.

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| CTA 높이 45~46 | 48 |
| 구매하기 높이 31, 위아래 안쪽 7 | 32 |
| "다시 진단하기" `tertiary` | `muted-foreground` |
| 배너 버튼 글자 #6F844B (직접 입력) | `primary` |
| 배너 버튼 화살표 14 | 16 |
| 비활성 CTA 배경 `border/strong` | `disabled` |

## 출처

Figma 컴포넌트 페이지: `CTA Button L` (on/off), `CTA Button M`, `CTA Button`, `Tap/L`
완성본: 결과 페이지, 제품비교, 피부진단 촬영 결과, 홈 배너
