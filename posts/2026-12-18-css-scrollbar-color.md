## CSS scrollbar-color로 스크롤바 색상을 네이티브하게 커스터마이징하기

예전에는 스크롤바 디자인을 바꾸려면 `::-webkit-scrollbar` 같은 벤더 프리픽스 의사 엘리먼트를 브라우저별로 따로 작성해야 했습니다. 표준 CSS 속성인 `scrollbar-color`를 쓰면 엄지(thumb)와 트랙(track) 색상만 지정하면 되고, 최신 Chrome·Firefox·Safari에서 동일하게 동작합니다.

```css
.scroll-box {
  scrollbar-color: #6366f1 #e5e7eb; /* thumb track */
  scrollbar-width: thin; /* auto | thin | none */
}
```

다크 모드처럼 테마에 따라 색을 바꾸고 싶다면 CSS 변수와 묶어 쓰는 편이 편합니다.

```css
:root {
  --scrollbar-thumb: #6366f1;
  --scrollbar-track: #e5e7eb;
}

[data-theme="dark"] {
  --scrollbar-thumb: #818cf8;
  --scrollbar-track: #1f2937;
}

html {
  scrollbar-color: var(--scrollbar-thumb) var(--scrollbar-track);
}
```

- `scrollbar-width: none`으로 스크롤바 자체를 숨길 수도 있지만, 스크롤 가능 여부를 알려주는 단서가 사라지므로 접근성 측면에서는 신중하게 사용해야 합니다.
- 값을 `auto`로 두면 브라우저와 OS의 기본 스크롤바 스타일을 그대로 따릅니다. 테마 전환 시 깜빡임 없이 자연스럽게 바뀌는 것도 장점입니다.
- 더 세밀한 모양(두께, 모서리, 호버 효과 등)이 필요하면 여전히 `::-webkit-scrollbar` 계열 의사 엘리먼트가 필요하지만, 색상만 바꾸는 용도라면 `scrollbar-color` 하나로 충분합니다.
