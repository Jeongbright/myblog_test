## Promise.allSettled()로 여러 비동기 요청 중 일부 실패해도 나머지 결과 받기

여러 API를 동시에 호출할 때 `Promise.all()`을 쓰면, 그중 하나라도 실패하는 순간 전체가 즉시 reject되어 나머지 요청이 성공했더라도 그 결과를 받을 수 없습니다. 통계 위젯이나 대시보드처럼 "일부 데이터라도 보여주는 게 낫다"는 상황에서는 이 동작이 오히려 문제가 됩니다. `Promise.allSettled()`는 각 프로미스의 성공·실패 여부와 상관없이 모두 끝날 때까지 기다린 뒤, 결과를 배열로 돌려줍니다.

```js
const results = await Promise.allSettled([
  fetch('/api/profile').then(r => r.json()),
  fetch('/api/orders').then(r => r.json()),
  fetch('/api/notifications').then(r => r.json()),
]);

const data = results
  .filter(r => r.status === 'fulfilled')
  .map(r => r.value);

const errors = results.filter(r => r.status === 'rejected');
if (errors.length) {
  console.warn('일부 요청 실패:', errors.map(e => e.reason));
}
```

각 결과 객체는 `status`가 `'fulfilled'`면 `value`를, `'rejected'`면 `reason`을 담고 있습니다. try/catch로 개별 요청을 감싸지 않아도 실패한 항목만 따로 골라낼 수 있어 코드가 간결해집니다. 반대로 하나라도 실패하면 전체를 실패로 처리해야 하는 로직(예: 결제 단계의 여러 검증)에는 여전히 `Promise.all()`이 맞는 선택입니다.
