## ::selection 가상 요소로 텍스트 드래그 선택 영역 스타일링하기

사용자가 마우스로 텍스트를 드래그해 선택하면 브라우저는 기본적으로 파란색 배경에 흰 글씨를 입힙니다. 브랜드 컬러와 어울리지 않는 경우가 많은데, `::selection` 가상 요소를 쓰면 이 스타일을 손쉽게 바꿀 수 있습니다.

```css
::selection {
  background-color: #ffe28a;
  color: #1a1a1a;
}

/* 특정 영역에만 다른 선택 색을 적용할 수도 있습니다 */
.hero ::selection {
  background-color: #7c3aed;
  color: #ffffff;
}
```

적용 가능한 속성은 `background-color`, `color`, `text-shadow`, `-webkit-text-stroke` 정도로 제한되어 있습니다. `padding`이나 `border`, `border-radius` 같은 박스 모델 속성은 적용되지 않으니 참고하세요.

한 가지 주의할 점은 파이어폭스에서는 전역 선택자(`*::selection`)가 아니라 개별 요소나 `::selection` 단독 선택자로 써야 제대로 동작하는 경우가 있다는 것입니다. 또한 대비가 너무 낮은 색 조합을 쓰면 선택한 텍스트를 읽기 어려워지므로, 배경색과 글자색의 명도 차이를 충분히 주는 것이 좋습니다. 작은 디테일이지만 에디터나 문서 뷰어처럼 텍스트 선택이 잦은 페이지에서는 브랜드 톤을 살리는 데 유용합니다.
