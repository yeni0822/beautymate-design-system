# FAB

카메라 촬영 버튼입니다. 어느 화면에서 누르든 **화장대 · 화장품 · 얼굴** 촬영 메뉴가 펼쳐지고, 고른 대상에 따라 다른 흐름으로 이어집니다.

`확정` · 2026-12-04

## 이렇게 씁니다

- 누르면 항상 같은 메뉴 3개(화장대 · 화장품 · 얼굴)가 펼쳐진다
- 메뉴는 세이지 pill, FAB 자리는 닫기 버튼으로 바뀐다
- 열리면 뒤 화면을 어둡게 한다
- 하단 탭 위 오른쪽에 떠 있다. 시트·팝업·하단 CTA와 겹치면 숨긴다

## 베이스

```bash
npx shadcn@latest add button popover
```

`beauty/fab-menu` — Button + Popover.

---

## 메뉴와 흐름

| 메뉴 | 이어지는 흐름 |
|---|---|
| 화장대 | 내 화장대 촬영 → 제품 인식 → 화장대 등록 |
| 화장품 | 제품 촬영 → 등록 |
| 얼굴 | 얼굴 촬영 → 피부 진단 |

메뉴 순서(위에서부터 화장대 · 화장품 · 얼굴)는 고정입니다.

## 모양

| 요소 | 값 |
|---|---|
| FAB | 56 원형, `primary`, `shadow/md` |
| 카메라 아이콘 | `icon/size-9` (36), `primary-foreground` |
| 메뉴 pill | `primary` 면, `primary-foreground` 글자 · `body/xl-medium`, 높이 48, 폭 120, `rounded-full` |
| 메뉴 pill 사이 | `spacing/2` (8) |
| 메뉴 → 닫기 버튼 | `spacing/3` (12) |
| 닫기 버튼 | 56 원형, `secondary` 면, `X` `icon/size-6` · `secondary-foreground` |
| 뒤 화면 | `foreground` 40% |
| 정렬 | 메뉴와 버튼 모두 오른쪽 끝 맞춤 |

## 상황

### 상태

| 상태 | 모양 | 근거 |
|---|---|---|
| 닫힘 | FAB에 카메라 | 컴포넌트 페이지 `1` |
| 열림 | 메뉴 pill 3개가 위로 펼쳐지고, FAB 자리가 닫기 버튼으로 바뀐다 | 컴포넌트 페이지 `Frame 2147229539` |
| 눌림 | FAB `primary-pressed`, 메뉴 pill `primary-pressed` | 대비 |
| 닫기 | 닫기 버튼, 바깥 영역, 메뉴 선택 | 대비 |

### 놓이는 곳

| 상황 | 규칙 |
|---|---|
| 위치 | 오른쪽 16, 하단 탭 위 16 |
| 보이는 화면 | 하단 탭이 있는 메뉴 첫 화면 (홈 · AI추천 · 기록) |
| 숨기는 화면 | 바텀시트·팝업이 열렸을 때, 하단 고정 CTA가 있는 화면, 비교 화면, 촬영 화면 |
| 스크롤 | 그대로 떠 있다 |

## 규칙

| 규칙 | 고정/열림 | 근거 |
|---|---|---|
| 누르면 항상 화장대 · 화장품 · 얼굴 3개 | 🔒 고정 | 결정 (어느 상황에서도 모든 옵션) |
| 메뉴 pill은 `primary` 면 + 흰 글자 | 🔒 고정 | 결정. 완성본 연세이지 + 흰 글자는 대비 2.39 |
| 닫기 버튼은 `secondary` 면 + `foreground` X | 🔒 고정 | 결정. 완성본 흰 X는 대비 1.9 |
| 열리면 뒤 화면을 어둡게 | 🔒 고정 | 대비 |
| 그림자는 FAB에만 (메뉴 pill 없음) | 🔒 고정 | 결정 (Radius · Shadow) |
| 보이는 화면 범위 | 🔓 열림 | 대비. 새 메뉴 화면이 생기면 판단하고 보고한다 |

## 속성

| 속성 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `open` / `onOpenChange` | boolean / function | `false` | 메뉴 열림 |
| `onSelect` | (`vanity` · `product` · `face`) → void | — | 메뉴를 골랐을 때 |

```tsx
<FabMenu onSelect={(target) => startCapture(target)} />
```

## 토큰

`primary` · `primary-foreground` · `primary-pressed` · `secondary` · `secondary-foreground` · `foreground` · `shadow/md` · `radius/full` · `spacing/2` · `spacing/3` · `icon/size-9` · `icon/size-6` · `body/xl-medium`

## 접근성

- FAB `aria-label="촬영 메뉴 열기"`, `aria-expanded`
- 닫기 버튼 `aria-label="촬영 메뉴 닫기"`
- 메뉴는 `role="menu"`, 항목은 `role="menuitem"`. 열리면 첫 항목으로 초점 이동, Esc로 닫힘

## 같이 쓰는 부품

- [Bottom Navigation](bottom-navigation.md): FAB은 하단 탭 위 16
- [Shutter](shutter.md): 메뉴를 고른 뒤 촬영 화면의 촬영 버튼

## 하지 말 것

| ❌ | ✅ |
|---|---|
| 화면마다 다른 메뉴 | 항상 화장대 · 화장품 · 얼굴 |
| 연세이지 pill에 흰 글자 | `primary` pill |
| 시트·하단 CTA 위에 FAB | 숨긴다 |
| 메뉴 pill에 그림자 | 그림자는 FAB에만 |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 메뉴 pill sage/5 + 흰 글자 | `primary` + 흰 글자 |
| 닫기 버튼 sage/3 + 흰 X | `secondary` + `foreground` X |
| FAB 배경 #708D47 (직접 입력) | `primary` |
| 카메라 아이콘 Solar · 37 | Phosphor `Camera` · 36 |
| 홈의 카드형 촬영 메뉴 (직접 촬영 · 앨범 · AI 분석, 숨김 레이어) | 쓰지 않음 |

## 출처

Figma 컴포넌트 페이지: `1` (FAB), `Frame 2147229539` (촬영 메뉴)
완성본: 홈, 상황&성분별 추천, 기록
