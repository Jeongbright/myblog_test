## HTML details의 name 속성으로 JS 없이 아코디언 그룹 만들기

`<details>`/`<summary>`로 아코디언을 만들 때, "하나를 열면 나머지는 자동으로 닫히는" 동작까지 넣으려면 보통 JS로 다른 `<details>`를 찾아 `open` 속성을 꺼주는 코드가 필요했습니다. 지금은 `<details>`에 같은 `name` 값을 지정하는 것만으로 브라우저가 이 동작을 네이티브로 처리해줍니다. 라디오 버튼의 `name` 그룹과 같은 개념입니다.

```html
<details name="faq">
  <summary>배송은 얼마나 걸리나요?</summary>
  <p>평균 2~3일 소요됩니다.</p>
</details>

<details name="faq">
  <summary>교환·환불은 어떻게 하나요?</summary>
  <p>수령 후 7일 이내에 가능합니다.</p>
</details>

<details name="faq">
  <summary>해외 배송도 되나요?</summary>
  <p>일부 국가에 한해 지원합니다.</p>
</details>
```

같은 `name`을 가진 `<details>` 중 하나를 열면 같은 그룹의 나머지는 모두 자동으로 닫힙니다. 각 `<details>`에 수동으로 이벤트 리스너를 달아 형제 요소를 닫아주던 코드를 전부 걷어낼 수 있다는 뜻입니다. 그룹을 나누고 싶다면 `name` 값만 다르게 주면 되고, 폼처럼 서로 다른 섹션의 아코디언이 서로 간섭하지 않게 관리하기도 쉽습니다. 기존 `<details>` 마크업에 속성 하나만 추가하면 되므로 적용 비용도 거의 없습니다.
