## CSS line-clamp으로 여러 줄 텍스트 말줄임표 처리하기

카드 목록에서 본문 미리보기를 두세 줄까지만 보여주고 나머지는 말줄임표(...)로 자르고 싶을 때, `white-space: nowrap`과 `text-overflow: ellipsis`는 한 줄짜리 텍스트에만 동작합니다. 여러 줄을 자르려면 `line-clamp` 관련 속성을 함께 써야 합니다.

```css
.card-summary {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3; /* 3줄까지만 보여주고 자르기 */
  line-clamp: 3;          /* 표준 속성(최신 Chrome·Firefox) */
  overflow: hidden;
}
```

`-webkit-line-clamp`은 오랫동안 웹킷 전용 비표준 속성이었지만 모든 주요 브라우저가 구현해 사실상 표준처럼 쓰여 왔고, 최근에는 `-webkit-` 접두사 없는 `line-clamp` 표준 속성도 최신 Chrome·Firefox에서 지원되기 시작했습니다. 다만 지원 범위가 아직 완전히 겹치지 않으므로, 폭넓은 호환성이 필요하다면 예시처럼 두 속성을 함께 쓰고 `display: -webkit-box`, `overflow: hidden`도 그대로 유지하는 것이 안전합니다. 자바스크립트로 글자 수를 세어 자르는 방식과 달리 실제 폰트 크기·너비에 맞춰 줄 단위로 자동으로 잘리기 때문에, 반응형 레이아웃에서 특히 유용합니다.
