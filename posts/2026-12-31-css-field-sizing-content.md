## CSS field-sizing: content로 textarea 자동 크기 조절하기

내용이 늘어나는 만큼 `<textarea>` 높이도 같이 늘어나게 하려면, 보통 `scrollHeight`를 읽어 `input` 이벤트마다 `style.height`를 다시 계산하는 JS 코드가 필요했습니다. `field-sizing: content` 속성을 쓰면 이 작업을 CSS 한 줄로 대체할 수 있습니다. 폼 컨트롤의 크기 결정 방식 자체를 "고정 크기"에서 "내용 기반"으로 바꿔주는 속성입니다.

```css
textarea {
  field-sizing: content;
  min-height: 2.5em;
  max-height: 12em;
}
```

`min-height`/`max-height`로 최소·최대 범위를 잡아두면, 그 범위 안에서는 줄바꿈될 때마다 textarea가 자동으로 늘어나고 줄어듭니다. `<input>`에도 적용할 수 있어서, 글자 수에 따라 폭이 변하는 검색창 같은 UI도 같은 방식으로 처리할 수 있습니다. 다만 2024년 말 기준 Chrome/Edge 계열에서만 지원되고 Safari·Firefox는 아직 지원하지 않으므로, 지원하지 않는 브라우저에서는 기존처럼 고정 높이에 `overflow-y: auto`가 적용되도록 기본값을 함께 지정해두는 점진적 향상 방식으로 쓰는 것이 안전합니다.
