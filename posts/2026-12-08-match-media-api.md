## matchMedia API로 자바스크립트에서 반응형 분기 처리하기

CSS 미디어 쿼리는 `@media`로 처리되지만, 모바일에서는 드롭다운 메뉴를 토글 방식으로 바꾸거나 데스크톱에서만 차트를 그리는 등 자바스크립트 로직 자체를 분기해야 할 때가 있습니다. 이럴 때 `resize` 이벤트에서 `window.innerWidth`를 매번 확인하는 대신, `window.matchMedia()`로 같은 미디어 쿼리 문법을 그대로 써서 상태 변화를 감지할 수 있습니다.

```js
const mql = window.matchMedia('(max-width: 768px)');

function handleChange(e) {
  if (e.matches) {
    enableMobileNav();
  } else {
    disableMobileNav();
  }
}

handleChange(mql); // 초기 상태 반영
mql.addEventListener('change', handleChange);
```

- `matchMedia()`는 `MediaQueryList` 객체를 반환하며, `.matches`로 현재 조건 충족 여부를 바로 확인할 수 있습니다.
- `change` 이벤트는 뷰포트 크기가 바뀌어 조건의 충족 여부(true/false)가 실제로 바뀔 때만 발생하므로, `resize`처럼 매 프레임 호출되지 않아 효율적입니다.
- 과거 코드에서는 `addListener`/`removeListener`를 쓰기도 했는데, 이는 폐기(deprecated) 예정이므로 표준 `addEventListener`/`removeEventListener`를 사용하는 것이 좋습니다.
- 더 이상 필요 없을 때는 `removeEventListener`로 정리해, 더 이상 존재하지 않는 DOM 요소를 참조하는 리스너가 남지 않도록 합니다.
