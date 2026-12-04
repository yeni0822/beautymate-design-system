# Icon

아이콘은 Phosphor Icons 하나만 씁니다.

## 이렇게 씁니다

- **Phosphor** 외 다른 세트를 섞지 않는다
- 기본은 선(regular), 선택·활성·완료는 채움(fill)
- 아이콘만 있는 버튼은 아이콘 크기와 상관없이 터치 영역 44 × 44, `aria-label` 필수
- 촬영 메뉴의 얼굴·화장품·화장대 그림은 아이콘이 아니라 [FAB](../components/fab.md) 컴포넌트의 일부다

```tsx
import { House, Heart, MagnifyingGlass } from "@phosphor-icons/react";
```

---

## 크기

이름은 코드(Tailwind `size-*`) 기준입니다. Figma에서는 마침표 대신 `-`를 씁니다.

| 토큰 | 코드 | 값 | 사용처 |
|---|---|---|---|
| `icon/size-3` | `size-3` | 12 | 제품 카드 별점 |
| `icon/size-4` | `size-4` | 16 | 비교 결과 별점, 작은 닫기, 글자 옆 화살표 |
| `icon/size-6` | `size-6` | 24 | **기본.** 하단 탭, 닫기, 촬영 단계 체크, 검색창 안 돋보기 |
| `icon/size-8` | `size-8` | 32 | 헤더 아이콘 (알림·검색·뒤로가기) |
| `icon/size-9` | `size-9` | 36 | 위로 가기 버튼, FAB 카메라 |

> **참고**
> Phosphor는 크기를 키우고 줄여서 쓰는 세트라, 12처럼 작은 크기에서는 선 아이콘이 뭉개질 수 있습니다. 12는 채움 모양(별점)에만 씁니다.

## 모양 · 색

| 상황 | 모양 | 색 |
|---|---|---|
| 기본 | 선 | `foreground` |
| 비활성 탭 | 선 | `tertiary` |
| 활성 탭 | 채움 | `primary` |
| 별점 | 항상 채움 | `rating` |
| 찜 하트 | 기본 선 → 누르면 채움 | `tertiary` → `favorite` |
| 완료 체크 | 채움 | `primary` |

## 하지 말 것

| ❌ | ✅ |
|---|---|
| Iconamoon, Material 등 다른 세트 | Phosphor |
| 21, 28, 34처럼 표에 없는 크기 | 표의 단계 |
| 아이콘 버튼에 라벨 없음 | `aria-label="알림"` |

## 완성본에서 바뀌는 것

| 완성본 | 바뀌는 값 |
|---|---|
| 아이콘 세트 10종 | Phosphor |
| 촬영 단계 체크 21 | 24 |
| 헤더 알림·검색 28, 뒤로가기 34 | 32 |
| FAB 카메라 37 | 36 |
