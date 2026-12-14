## Intl.ListFormat으로 배열을 자연스러운 문장으로 이어붙이기

태그 목록이나 참여자 이름을 화면에 보여줄 때 `["사과", "바나나", "포도"].join(', ')`로 처리하면 "사과, 바나나, 포도"처럼 기계적인 나열이 됩니다. `Intl.ListFormat`을 쓰면 로케일에 맞는 자연스러운 접속사("그리고", "또는" 등)를 붙여 문장처럼 읽히게 만들 수 있습니다.

```js
const formatter = new Intl.ListFormat('ko', {
  style: 'long',
  type: 'conjunction',
});

formatter.format(['사과', '바나나', '포도']);
// "사과, 바나나 및 포도"

const enFormatter = new Intl.ListFormat('en', { type: 'disjunction' });
enFormatter.format(['Mon', 'Tue', 'Wed']);
// "Mon, Tue, or Wed"
```

- `type`은 `conjunction`(그리고/및), `disjunction`(또는), `unit`(단위 나열, 접속사 없이) 세 가지를 지원합니다.
- `style`은 `long`, `short`, `narrow`로 표현 길이를 조절할 수 있어, 좁은 UI에서는 `narrow`를 쓰는 식으로 공간을 아낄 수 있습니다.
- 직접 `join` 로직에 조건문을 넣어 "마지막 항목 앞에만 '및' 붙이기" 같은 코드를 짜는 대신, 로케일별 규칙(쉼표 위치, 접속사 번역)을 브라우저가 대신 처리해주므로 다국어 서비스에서 특히 유용합니다.
