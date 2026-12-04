# 시작하기

BEAUTYMATE 디자인 시스템을 처음 쓰는 사람과 AI를 위한 안내입니다. 내 역할에 맞는 부분부터 읽으세요.

| 나는 | 읽는 순서 |
|---|---|
| 디자이너 | [Figma에서 쓰기](#figma에서-쓰기) → 파운데이션 → 컴포넌트 |
| 개발자 | [코드에서 쓰기](#코드에서-쓰기) → 파운데이션 → 컴포넌트 |
| AI (Claude Code) | [AI에게 맡기기](#ai에게-맡기기)의 문장을 `CLAUDE.md`에 넣으면 작업마다 알아서 읽습니다 |

---

## 문서가 있는 곳

디자인 시스템 문서는 앱 코드와 같은 GitHub 저장소에 있습니다. 코드가 바뀔 때 문서도 같이 고치기 위해서입니다.

```
beautymate/
├── CLAUDE.md                   ← AI가 작업마다 가장 먼저 읽는 파일
├── docs/design-system/
│   ├── INDEX.md                ← 목차. 무엇이 어디 있는지
│   ├── intro.md                ← 소개
│   ├── getting-started.md      ← 지금 이 문서
│   ├── foundations/            ← 색 · 글자 · 간격 · 모서리와 그림자 · 아이콘
│   ├── tokens/globals.css      ← 토큰 원본. src/app/globals.css 로 복사해서 쓴다
│   ├── components/             ← 부품 10개
│   └── recipes/                ← 화면 조립 순서
└── src/
    ├── app/globals.css         ← 토큰 값이 실제로 정의된 곳
    └── components/
        ├── ui/                 ← shadcn/ui 원본 부품
        └── beauty/             ← BEAUTYMATE 전용 부품
```

| 무엇을 찾나 | 어디서 |
|---|---|
| 토큰의 실제 값 | Figma 변수, `src/app/globals.css` |
| 토큰을 언제 쓰는지 | `docs/design-system/foundations/` |
| 부품의 모양 | Figma 라이브러리 |
| 부품을 쓰는 법과 하지 말 것 | `docs/design-system/components/` |

> **참고**
> 값과 사용 기준이 다르게 적혀 있으면 문서를 기준으로 하고, 다른 곳을 문서에 맞춰 고칩니다.

---

## Figma에서 쓰기

**라이브러리:** `[Figma 라이브러리 링크 — 정리 후 추가]`

### 변수

| 컬렉션 | 내용 | 예 |
|---|---|---|
| Atomic | 원시 색. 직접 쓰지 않는다 | `sage/7`, `gray/8` |
| Semantic | 역할 색. **화면에는 이것만 쓴다** | `primary`, `muted-foreground`, `warning` |
| Scale | 간격, 모서리, 아이콘 크기 | `spacing/4`, `radius/lg`, `icon/size-6` |

### 스타일

| 종류 | 이름 규칙 | 예 |
|---|---|---|
| 글자 | `역할/크기-굵기` | `title/md-semibold`, `body/md-regular` |
| 그림자 | `shadow/크기` | `shadow/md` |

### 지킬 것

- 색·글자·간격은 변수와 스타일에서만 고른다. 값을 직접 입력하지 않는다
- 화면에는 Semantic 변수만 쓴다. Atomic 변수를 바로 쓰지 않는다
- 필요한 값이 없으면 새로 만들지 말고 문서 담당자에게 묻는다

---

## 코드에서 쓰기

### 기술 스택

| 구분 | 사용 | 고른 이유 |
|---|---|---|
| 프레임워크 | **Next.js** (React · TypeScript) | 가장 널리 쓰는 React 프레임워크라 자료와 사람을 구하기 쉽다 |
| 스타일 | **Tailwind CSS v4** | 토큰을 클래스 이름으로 바로 쓸 수 있다 (`bg-primary`, `p-4`) |
| 부품 | **shadcn/ui** | 부품 코드를 저장소에 복사해 직접 고칠 수 있다. 이 시스템의 기반 |
| 아이콘 | **Phosphor Icons** | 파운데이션의 아이콘 기준 |
| 글꼴 | **Pretendard** | 파운데이션의 글자 기준 |

> **주의**
> shadcn/ui는 웹용입니다. 나중에 네이티브 앱(iOS·Android)으로 만들게 되면 부품은 다시 만들어야 하지만, 토큰과 이 문서의 사용 기준은 그대로 씁니다.

### 설치

새 프로젝트를 만듭니다.

```bash
npx create-next-app@latest beautymate --typescript --tailwind --app
```

shadcn/ui를 설정합니다.

```bash
npx shadcn@latest init
```

아이콘과 글꼴을 설치합니다.

```bash
npm i @phosphor-icons/react pretendard
```

그다음 `src/app/globals.css`의 내용을 [tokens/globals.css](tokens/globals.css)로 바꿉니다. 색·글자·그림자·모서리 토큰이 모두 들어 있습니다.

### 지킬 것

- 색은 토큰 클래스로만 쓴다. `bg-primary` ✅ / `bg-[#697D47]` ❌
- 간격·모서리는 토큰 단계만 쓴다. `p-4` ✅ / `p-[15px]` ❌
- shadcn에 있는 부품은 새로 만들지 않고 `components/ui/`의 것을 쓴다
- BEAUTYMATE에만 있는 부품(제품 카드, 하단 내비게이션 등)은 `components/beauty/`에 만든다

---

## AI에게 맡기기

### CLAUDE.md에 넣을 문장

저장소 맨 위 `CLAUDE.md`에 아래 내용을 붙여 넣으세요. Claude Code는 작업을 시작할 때마다 이 파일을 먼저 읽습니다.

```markdown
## UI / Design

UI를 만들거나 고치는 작업은 구현을 시작하기 전에 아래 순서를 따른다.

1. `docs/design-system/INDEX.md`를 읽고, 이번 작업에 필요한 파운데이션과 컴포넌트 문서를 찾는다.
2. 찾은 문서를 읽고 그 기준대로 만든다.
3. 문서에 없는 색·간격·크기는 만들지 않는다. 필요하면 멈추고 사람에게 묻는다.
4. 작업이 끝나면 아래를 보고한다.
   - 사용한 컴포넌트
   - 문서에 없어서 임의로 정한 것 (없으면 "없음")
```

### Figma 화면을 코드로 만들 때

Claude Code에 Figma 화면 링크를 주고 이렇게 요청합니다.

```text
이 Figma 화면을 구현해줘. 디자인 시스템 문서를 먼저 읽고,
Figma에 직접 입력된 값이 있으면 가장 가까운 토큰으로 바꿔서 써줘.
바꾼 값은 목록으로 알려줘.
```

> **참고**
> Figma 화면에 토큰이 아닌 값이 섞여 있어도, 이렇게 요청하면 AI가 문서 기준으로 맞춰서 만듭니다. 바꾼 목록을 보면 Figma 쪽에서 고칠 곳도 알 수 있습니다.

---

## 기준을 바꾸고 싶을 때

기준이 맞지 않거나 새 값이 필요하면 GitHub에서 Issue로 제안합니다. 결정되면 문서를 고치고 버전을 올립니다.
