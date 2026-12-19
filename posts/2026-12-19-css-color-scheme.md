## CSS color-scheme 속성으로 네이티브 폼 컨트롤 다크 모드 대응하기

다크 모드 스타일을 직접 구현해도 체크박스, 라디오 버튼, select 드롭다운, 스크롤바 같은 브라우저 기본 UI는 여전히 밝은 색 그대로 남아 어색해 보일 때가 있습니다. `color-scheme` 속성을 지정하면 브라우저가 이런 네이티브 UI 요소의 색을 자동으로 맞춰줍니다.

```css
:root {
  color-scheme: light dark;
}
```

이렇게 선언하면 사용자의 시스템 설정(`prefers-color-scheme`)에 따라 체크박스, select, 스크롤바 등이 자동으로 어두운 테마로 바뀝니다. 토글 버튼으로 다크 모드를 직접 제어한다면 값을 하나만 지정하면 됩니다.

```css
[data-theme="dark"] {
  color-scheme: dark;
}
```

- `<meta name="color-scheme" content="light dark">` 태그로도 동일하게 지정할 수 있습니다.
- 이 속성이 페이지 배경색이나 글자색까지 자동으로 바꿔주는 건 아닙니다. 그런 커스텀 색상은 여전히 직접 지정해야 하며, `color-scheme`은 브라우저가 그리는 네이티브 위젯에만 영향을 줍니다.
- `light-dark()` 함수와 함께 쓰면 커스텀 색상도 같은 테마 선언 하나로 함께 관리할 수 있습니다.
