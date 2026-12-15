## CSS font-display로 웹폰트 로딩 중 텍스트 깜빡임(FOIT) 막기

웹폰트를 쓰면 폰트 파일이 로드되기 전까지 브라우저가 기본적으로 텍스트를 숨겨버립니다(FOIT, Flash of Invisible Text). 느린 네트워크에서는 사용자가 몇 초간 빈 화면만 보게 되죠. `@font-face`에 `font-display` 속성 하나만 추가하면 이 동작을 제어할 수 있습니다.

```css
@font-face {
  font-family: 'Pretendard';
  src: url('/fonts/pretendard.woff2') format('woff2');
  font-display: swap;
}
```

`font-display`가 지원하는 값들:

- `auto` — 브라우저 기본 동작(대개 FOIT)
- `block` — 짧게 숨겼다가(보통 3초) 안 불러와지면 폴백 폰트로 표시, 이후 웹폰트로 교체
- `swap` — 즉시 폴백 폰트로 보여주고, 로드 완료 시 웹폰트로 교체. 본문 텍스트에 가장 무난한 선택
- `fallback` — 아주 짧게(약 100ms) 숨긴 뒤 폴백 폰트 표시, 로드가 늦으면 교체를 포기하고 폴백 유지
- `optional` — `fallback`과 비슷하지만 네트워크 상황에 따라 브라우저가 아예 웹폰트 적용을 건너뛸 수 있음

`swap`은 로딩 중 폴백 폰트와 웹폰트의 글자 폭이 달라 레이아웃이 살짝 흔들리는 FOUT(Flash of Unstyled Text)를 유발할 수 있는데, 이때는 `size-adjust`, `ascent-override` 같은 `@font-face` 디스크립터로 폴백 폰트의 메트릭을 웹폰트에 맞춰 흔들림을 줄일 수 있습니다. 본문처럼 가독성이 중요한 텍스트는 `swap`, 로고나 장식적 요소처럼 빠지면 티가 나는 폰트는 `optional`이 적합한 경우가 많습니다.
