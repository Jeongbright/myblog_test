## CSS @starting-style로 display: none 요소도 등장 애니메이션 주기

`opacity`나 `transform`에 트랜지션을 걸어도, 요소가 `display: none`이나 `visibility: hidden` 상태에서 보이는 상태로 바뀌는 순간에는 트랜지션이 동작하지 않습니다. 브라우저가 "처음부터 그 값이었던 것"으로 취급하기 때문입니다. `@starting-style`은 이 시작 상태를 따로 지정해, 나타나는 순간에도 전환 효과를 적용할 수 있게 해줍니다.

```css
.toast {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 0.3s, transform 0.3s, display 0.3s allow-discrete;
}

.toast[hidden] {
  display: none;
  opacity: 0;
  transform: translateY(-8px);
}

@starting-style {
  .toast {
    opacity: 0;
    transform: translateY(-8px);
  }
}
```

```js
toast.removeAttribute('hidden'); // 사라짐 ↔ 등장이 모두 애니메이션됨
```

- `display`처럼 본래 트랜지션이 불가능한 속성도 `allow-discrete` 키워드를 붙이면 트랜지션 목록에 넣을 수 있습니다. 이때 `@starting-style` 없이는 등장 애니메이션이 생략됩니다.
- `<dialog>`나 `popover` 요소에도 그대로 적용돼, JS로 `requestAnimationFrame` 두 번 돌리는 식의 트릭 없이 open/close 애니메이션을 CSS만으로 구현할 수 있습니다.
- 2024년 이후 주요 브라우저에 모두 구현되어 있지만, 지원하지 않는 환경에서는 그냥 트랜지션 없이 즉시 상태가 바뀌므로 점진적 향상(progressive enhancement)으로 안전하게 추가할 수 있습니다.
