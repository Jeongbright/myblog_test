## VisualViewport API로 모바일 키보드가 뜰 때 레이아웃 깨짐 막기

모바일에서 입력창을 탭하면 가상 키보드가 올라오면서 화면 하단에 고정해 둔 버튼이나 내비게이션이 밀리거나 가려지는 경우가 많습니다. 키보드가 떠도 `window.innerHeight`는 그대로이고, 실제로 보이는 영역만 줄어들기 때문입니다. 이럴 때는 `window.visualViewport`로 실제 보이는 뷰포트 크기를 감지할 수 있습니다.

```js
const footer = document.querySelector('.fixed-footer');

if (window.visualViewport) {
  window.visualViewport.addEventListener('resize', () => {
    const vv = window.visualViewport;
    const keyboardHeight = window.innerHeight - vv.height;
    footer.style.transform = keyboardHeight > 0
      ? `translateY(-${keyboardHeight}px)`
      : 'translateY(0)';
  });
}
```

- `visualViewport.height`는 키보드나 브라우저 UI로 가려진 만큼 줄어든, 실제로 보이는 높이를 돌려줍니다.
- `resize` 이벤트 외에 `scroll` 이벤트도 지원해서, 키보드가 뜬 상태로 페이지가 스크롤될 때도 위치를 다시 계산할 수 있습니다.
- 구형 브라우저에는 `window.visualViewport`가 없을 수 있으니, 사용 전에 존재 여부를 확인하는 분기를 남겨두는 것이 안전합니다.
