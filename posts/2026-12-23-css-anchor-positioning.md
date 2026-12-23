## CSS Anchor Positioning으로 자바스크립트 없이 툴팁 위치 잡기

버튼 옆에 툴팁이나 드롭다운을 띄울 때 보통 `getBoundingClientRect()`로 버튼 좌표를 구하고 `position: absolute`로 계산해 붙였습니다. CSS Anchor Positioning은 이 작업을 CSS만으로 처리합니다. 기준이 되는 요소에 `anchor-name`을 지정하고, 띄울 요소에서 `position-anchor`와 `anchor()` 함수로 그 기준점을 참조하면 됩니다.

```css
.anchor-btn {
  anchor-name: --my-anchor;
}

.tooltip {
  position: fixed;
  position-anchor: --my-anchor;
  top: anchor(bottom);
  left: anchor(center);
  translate: -50% 8px;

  position-try-fallbacks: flip-block;
}
```

```html
<button class="anchor-btn" popovertarget="tip">도움말</button>
<div class="tooltip" id="tip" popover>설명 텍스트</div>
```

- `anchor-name`은 기준 요소에, `position-anchor`는 위치를 잡을 요소에 지정해 서로 연결합니다. 하나의 anchor에 여러 요소를 연결할 수 있습니다.
- `anchor()` 함수는 `top`, `bottom`, `left`, `right`, `center` 같은 키워드나 퍼센트 값을 받아 기준 요소의 특정 지점을 좌표로 돌려줍니다.
- `position-try-fallbacks: flip-block` 같은 값을 주면 툴팁이 뷰포트 밖으로 넘어갈 때 브라우저가 자동으로 반대쪽으로 뒤집어 배치해 줍니다. JS로 직접 충돌 감지를 구현할 필요가 없습니다.
- `popover` 속성과 함께 쓰면 top layer에 렌더링되면서도 anchor에 맞춰 위치가 잡히므로, 커스텀 드롭다운/툴팁 조합으로 특히 유용합니다.
- 아직 Chromium 계열 브라우저 위주로 지원되므로, `@supports (anchor-name: --a) { ... }`로 감싸 지원하지 않는 브라우저에서는 기존 JS 기반 포지셔닝으로 폴백하는 것이 안전합니다.
