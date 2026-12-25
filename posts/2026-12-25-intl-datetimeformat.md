## Intl.DateTimeFormat이란

날짜를 `2026. 12. 25.` 같은 형식으로 보여주려고 moment.js나 dayjs를 설치하기 전에, 브라우저 내장 `Intl.DateTimeFormat`을 먼저 떠올려 보세요. 로케일과 옵션만 지정하면 지역화된 날짜·시간 문자열을 바로 얻을 수 있습니다.

```js
const date = new Date('2026-12-25T09:30:00');

const kr = new Intl.DateTimeFormat('ko-KR', {
  dateStyle: 'long',
  timeStyle: 'short',
});
console.log(kr.format(date)); // 2026년 12월 25일 오전 9:30

const us = new Intl.DateTimeFormat('en-US', {
  year: 'numeric',
  month: 'short',
  day: '2-digit',
});
console.log(us.format(date)); // Dec 25, 2026
```

반복 렌더링 시에는 포맷터 인스턴스를 재사용하는 것이 중요합니다. 리스트를 그릴 때마다 `new Intl.DateTimeFormat(...)`을 새로 만들지 말고, 컴포넌트 바깥이나 모듈 스코프에 한 번만 생성해 `format()`만 반복 호출하세요.

```js
const listFormatter = new Intl.DateTimeFormat('ko-KR', { dateStyle: 'medium' });

function renderDate(date) {
  return listFormatter.format(date); // 매번 재사용
}
```

`formatRange(start, end)`를 쓰면 "12월 20일 – 25일"처럼 기간도 한 번에 포맷할 수 있어, 예약 시스템이나 통계 화면에서 시작일·종료일을 각각 포맷해 문자열을 수동으로 합치는 코드를 줄일 수 있습니다. 사용자의 브라우저 locale을 그대로 쓰고 싶다면 첫 인자를 생략하면 됩니다.
