## CSS scroll-margin-top으로 고정 헤더가 앵커 링크 가리는 문제 해결하기

페이지 상단에 `position: sticky`나 `fixed`로 고정 헤더를 두면, `#section`처럼 앵커 링크나 `scrollIntoView()`로 이동했을 때 목표 요소의 윗부분이 헤더에 가려지는 문제가 흔히 생깁니다. 예전에는 목표 요소 앞에 빈 `div`를 끼워 넣거나 `padding-top` + `margin-top: -N` 트릭으로 억지로 공간을 만들었지만, `scroll-margin-top`을 쓰면 요소 자체에 "스크롤될 때 이만큼 여백을 두라"고 지정할 수 있어 훨씬 깔끔합니다.

```css
section[id] {
  scroll-margin-top: 80px; /* 고정 헤더 높이만큼 */
}
```

이렇게 하면 `<a href="#section2">`를 클릭하거나 JS에서 `document.querySelector('#section2').scrollIntoView({ behavior: 'smooth' })`를 호출해도, 브라우저가 알아서 헤더 높이만큼 더 내려가서 멈춥니다.

- 가로 스크롤 영역이나 캐러셀에는 `scroll-margin-left/right`도 동일한 방식으로 쓸 수 있습니다.
- 헤더 높이가 반응형으로 바뀐다면 CSS 커스텀 프로퍼티(`--header-h`)를 만들어 헤더 쪽과 `scroll-margin-top` 양쪽에서 같이 참조하면 값이 어긋나지 않습니다.
- 레이아웃을 건드리지 않는 순수 CSS 해결책이라 기존 마크업이나 JS 스크롤 로직을 바꿀 필요가 없습니다.
