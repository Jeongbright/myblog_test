## CSS grid-template-areas로 레이아웃 영역에 이름 붙여 관리하기

그리드 레이아웃을 `grid-column`, `grid-row`의 숫자 좌표로 짜다 보면 어느 셀이 헤더인지 사이드바인지 코드만 봐서는 알기 어렵습니다. `grid-template-areas`를 쓰면 레이아웃 구조를 텍스트 그림처럼 선언하고, 각 자식 요소는 이름으로만 위치를 지정할 수 있어 가독성이 크게 올라갑니다.

```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  min-height: 100vh;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main; }
.footer  { grid-area: footer; }
```

모바일에서는 미디어 쿼리 안에서 `grid-template-areas`만 다시 선언하면 되고, HTML 구조나 `grid-area` 지정은 그대로 둬도 됩니다.

```css
@media (max-width: 600px) {
  .layout {
    grid-template-columns: 1fr;
    grid-template-areas:
      "header"
      "main"
      "sidebar"
      "footer";
  }
}
```

- 같은 이름을 가로·세로로 이어 쓰면 해당 셀들이 하나로 병합됩니다. 빈 칸은 `.`으로 표시하면 해당 위치에 트랙만 만들고 요소는 배치하지 않습니다.
- 각 행의 문자열 길이(칼럼 수)는 반드시 같아야 하며, 다르면 선언 자체가 무효 처리됩니다.
- 숫자 좌표 방식과 섞어 써도 되지만, 레이아웃이 복잡해질수록 이름 방식이 디버깅과 반응형 분기 모두에서 더 유리합니다.
