## HTMLFormElement.requestSubmit()으로 유효성 검사까지 통과하는 폼 제출하기

폼을 자바스크립트로 제출할 때 흔히 `form.submit()`을 쓰는데, 이 메서드는 `required`, `pattern` 같은 유효성 검사를 건너뛰고 `submit` 이벤트도 발생시키지 않습니다. 반면 `form.requestSubmit()`은 사용자가 실제로 제출 버튼을 누른 것과 동일하게 동작해서, 유효성 검사와 이벤트 리스너가 모두 정상적으로 실행됩니다.

```js
const form = document.querySelector('#signup-form');

document.querySelector('#save-draft').addEventListener('click', () => {
  form.requestSubmit();
});

form.addEventListener('submit', (e) => {
  console.log('유효성 검사를 통과했을 때만 여기가 호출됩니다.');
});
```

특정 버튼을 기준으로 제출하려면 해당 버튼을 인자로 넘기면 됩니다. 이 경우 버튼에 지정된 `formaction`, `formmethod` 속성이 그대로 반영됩니다.

```js
const printButton = document.querySelector('#submit-and-print');
form.requestSubmit(printButton);
```

- `form.submit()`은 유효성 검사 없이 즉시 전송하므로, 입력값 검증이 필요한 폼이라면 `requestSubmit()`을 써야 의도한 흐름이 깨지지 않습니다.
- 폼 밖에 있는 버튼이라도 `form="폼id"` 속성과 함께 쓰면 레이아웃 제약 없이 같은 효과를 낼 수 있습니다.
