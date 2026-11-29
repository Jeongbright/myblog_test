## Object.groupBy()로 reduce 없이 배열 그룹화하기

배열을 특정 기준으로 묶을 때 흔히 `reduce`로 빈 객체를 만들고 키가 있는지 확인한 뒤 push하는 코드를 반복해서 작성하게 됩니다. ES2024에 추가된 `Object.groupBy()`는 이 패턴을 한 줄로 줄여줍니다.

```js
const todos = [
  { title: "장보기", status: "done" },
  { title: "청소", status: "pending" },
  { title: "운동", status: "done" },
];

const grouped = Object.groupBy(todos, (todo) => todo.status);
// { done: [...], pending: [...] }
```

두 번째 인자로 각 요소에서 그룹 키를 뽑아내는 콜백을 넘기면, 반환값을 키로 사용해 `null` 프로토타입 객체에 배열로 묶어줍니다. 결과를 `Map`으로 받고 싶다면 `Map.groupBy()`를 쓰면 되는데, 문자열이 아닌 객체나 숫자를 키로 써야 할 때 특히 유용합니다. 두 함수 모두 원본 배열은 건드리지 않고 새 결과만 반환하므로 안전하게 사용할 수 있습니다. 다만 비교적 최신 기능이라 구형 브라우저를 지원해야 한다면 폴리필이나 기존 `reduce` 방식을 함께 고려해야 합니다.
