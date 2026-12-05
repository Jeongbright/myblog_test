## Intl.Segmenter로 글자 수 세기와 줄바꿈 제대로 처리하기

문자열을 `slice()`나 `length`로 자르면 이모지나 한글 자모, 결합 문자가 깨지는 경우가 있습니다. 자바스크립트 문자열은 UTF-16 코드 유닛 단위라서, 사람이 보는 "글자 하나"(grapheme)와 내부 단위가 다르기 때문입니다. `Intl.Segmenter`는 로캘을 고려해 텍스트를 글자(grapheme)·단어(word)·문장(sentence) 단위로 정확히 나눠주는 표준 API로, 별도 라이브러리 없이 이 문제를 해결할 수 있습니다.

```js
const segmenter = new Intl.Segmenter('ko', { granularity: 'grapheme' });
const text = '안녕👨‍👩‍👧‍👦하세요';

const graphemes = [...segmenter.segment(text)].map(s => s.segment);
console.log(graphemes.length); // 이모지 하나를 1글자로 정확히 셈
console.log(graphemes.slice(0, 3).join('')); // 중간이 깨지지 않게 자르기
```

`granularity: 'word'`로 바꾸면 단어 단위 분리도 가능한데, 공백이 없는 언어(한국어, 일본어, 중국어)에서도 로캘에 맞춰 적절히 끊어주므로 글자 수 제한 입력창, 요약 미리보기, 검색어 하이라이트 같은 기능을 구현할 때 특히 유용합니다. 지원 브라우저가 비교적 최신이므로, 구형 환경을 지원해야 한다면 폴리필이나 대체 로직을 함께 고려하세요.
