## CSS backdrop-filter로 유리 질감 UI 가볍게 만들기

모달이나 상단 내비게이션에 반투명 유리 느낌을 주고 싶을 때, `background`에 투명도만 주면 뒤 배경이 밋밋하게 비칠 뿐 흐려지지는 않습니다. 뒤쪽 배경 자체를 블러 처리하려면 `backdrop-filter`를 쓰면 됩니다.

```css
.glass-panel {
  background: rgb(255 255 255 / 60%);
  backdrop-filter: blur(12px) saturate(140%);
  -webkit-backdrop-filter: blur(12px) saturate(140%); /* Safari 지원용 */
  border: 1px solid rgb(255 255 255 / 30%);
}
```

`blur` 외에 `saturate`, `brightness` 등도 함께 조합할 수 있어 단순 블러보다 생동감 있는 유리 질감을 낼 수 있습니다. 다만 몇 가지 주의할 점이 있습니다.

- 구형 Safari는 `-webkit-` 접두사가 필요하므로 두 선언을 함께 적어야 합니다.
- `backdrop-filter`는 GPU 합성 비용이 커서, 스크롤 중인 긴 리스트 전체가 아니라 헤더·모달처럼 화면에 고정된 일부 요소에만 적용하는 것이 성능에 유리합니다.
- 지원 여부는 `@supports (backdrop-filter: blur(1px))`로 분기해, 미지원 브라우저에서는 불투명 배경으로 대체하는 폴백을 남겨두는 것이 안전합니다.
