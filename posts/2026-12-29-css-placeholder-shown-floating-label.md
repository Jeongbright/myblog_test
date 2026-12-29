## CSS :placeholder-shown으로 자바스크립트 없이 플로팅 레이블 만들기

입력 필드 위에 떠 있다가 타이핑을 시작하면 위로 올라가는 "플로팅 레이블"은 보통 JS로 포커스나 입력값을 감지해서 클래스를 토글하는 방식으로 구현합니다. 하지만 CSS `:placeholder-shown` 의사 클래스를 쓰면 이 로직을 순수 CSS만으로 대체할 수 있습니다. 이 의사 클래스는 `placeholder` 속성이 있는 입력 요소가 플레이스홀더 텍스트를 "보여주고 있는 동안"에만, 즉 값이 비어 있을 때만 매치됩니다.

```css
.field { position: relative; }

.field label {
  position: absolute;
  top: 0.6em;
  left: 0.75em;
  transition: all 0.15s ease;
  pointer-events: none;
}

.field input:not(:placeholder-shown) ~ label,
.field input:focus ~ label {
  top: -0.6em;
  font-size: 0.75em;
  background: #fff;
  padding: 0 0.25em;
}
```

핵심은 `input`에 빈 문자열이 아닌 `placeholder=" "`(공백 하나)를 반드시 지정해야 한다는 점입니다. `placeholder`가 아예 없으면 `:placeholder-shown`이 매치되지 않고, HTML 구조상 `label`은 `input` 뒤에 와야 `~` 형제 선택자로 연결할 수 있습니다. `input:not(:placeholder-shown)`은 "사용자가 값을 입력해 플레이스홀더가 더 이상 보이지 않는 상태"를 의미하므로, 여기에 `:focus` 조건을 더하면 포커스만 받고 아직 값이 없을 때도 레이블을 띄울 수 있습니다. 크로스 브라우저 지원도 넓어 바로 실무에 적용하기 좋습니다.
