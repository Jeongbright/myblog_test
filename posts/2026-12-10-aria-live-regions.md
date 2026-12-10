## aria-live로 동적으로 바뀌는 콘텐츠를 스크린 리더에 알리기

폼 제출 후 에러 메시지를 DOM에 추가하거나, 장바구니 개수를 자바스크립트로 갱신해도 스크린 리더 사용자는 포커스가 그 요소로 이동하지 않는 한 변경을 알아채지 못합니다. `aria-live` 속성을 붙인 영역 안에서 콘텐츠가 바뀌면, 브라우저가 이를 스크린 리더에 자동으로 알려줍니다.

```html
<div aria-live="polite" aria-atomic="true" id="cart-status"></div>

<script>
function updateCartCount(count) {
  document.getElementById('cart-status').textContent =
    `장바구니에 상품 ${count}개가 담겨 있습니다.`;
}
</script>
```

- `aria-live="polite"`는 사용자가 하던 작업을 끝낼 때까지 기다렸다가 변경 사항을 읽어줍니다. 에러나 경고처럼 즉시 알려야 하면 `"assertive"`를 쓰되, 남용하면 오히려 방해가 되므로 꼭 필요한 곳에만 씁니다.
- `aria-atomic="true"`를 주면 바뀐 일부 텍스트만이 아니라 영역 전체 내용을 다시 읽어줘서, "상품 3개"처럼 문장이 어색하게 끊기지 않습니다.
- live region은 페이지 로드 시점에 이미 DOM에 존재해야 동작합니다. 알림이 필요해진 순간 `aria-live` 속성과 요소를 한꺼번에 추가하면 스크린 리더가 놓칠 수 있으니, 빈 컨테이너를 미리 마크업에 심어두고 내용만 갱신하세요.
- `role="status"`(polite와 동일)나 `role="alert"`(assertive와 동일)로 대체할 수도 있어, 별도 속성 없이 의미를 드러내고 싶을 때 유용합니다.
