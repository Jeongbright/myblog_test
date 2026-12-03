## inputmode와 enterkeyhint로 모바일 키보드 최적화하기

전화번호나 인증번호를 입력하는 필드에서 모바일 사용자가 매번 숫자 키패드로 전환하느라 불편함을 겪는 경우가 많습니다. `type="tel"`, `type="email"` 같은 input type만으로도 어느 정도 해결되지만, 텍스트 형태를 유지해야 하는 입력창(검색창, 인증번호 입력 등)에서는 `inputmode` 속성으로 가상 키보드 종류를 더 세밀하게 지정할 수 있습니다.

```html
<input type="text" inputmode="numeric" pattern="[0-9]*" placeholder="인증번호 6자리">
<input type="text" inputmode="search" enterkeyhint="search" placeholder="검색어 입력">
<input type="email" inputmode="email" enterkeyhint="send">
```

`inputmode="numeric"`은 숫자 전용 키패드를, `inputmode="search"`는 검색에 특화된 키보드 레이아웃을 띄웁니다. `enterkeyhint`는 가상 키보드의 엔터 키 모양과 라벨을 "검색", "전송", "완료" 등으로 바꿔줘서 사용자가 다음 동작을 더 직관적으로 파악하게 해줍니다. 다만 두 속성 모두 입력값 자체를 검증하지는 않으므로, 숫자만 허용하려면 `pattern` 속성이나 JS 검증을 함께 사용해야 합니다. 별도의 CSS나 JS 없이 HTML 속성 추가만으로 적용되는 개선이라, 폼이 있는 페이지라면 지금 바로 적용해볼 만합니다.
