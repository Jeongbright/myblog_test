## EyeDropper API로 화면에서 바로 색상 추출하기

색상 선택 UI를 만들 때 보통 `<input type="color">`의 팔레트 안에서만 고르거나, 캔버스에 이미지를 그려 픽셀 값을 읽는 번거로운 방법을 썼습니다. `EyeDropper` API를 쓰면 브라우저가 스포이트 모드로 전환되어, 페이지 안은 물론 다른 창이나 OS 화면의 어떤 픽셀이든 클릭 한 번으로 색상 값을 가져올 수 있습니다.

```js
const button = document.querySelector('#pick-color');

button.addEventListener('click', async () => {
  if (!window.EyeDropper) {
    alert('이 브라우저는 EyeDropper를 지원하지 않습니다.');
    return;
  }

  const eyeDropper = new EyeDropper();

  try {
    const { sRGBHex } = await eyeDropper.open();
    document.body.style.setProperty('--picked-color', sRGBHex);
  } catch {
    // 사용자가 Esc 등으로 선택을 취소한 경우
  }
});
```

`open()`은 반드시 버튼 클릭 같은 사용자 제스처 안에서 호출해야 하며, 결과는 `sRGBHex` 문자열(`"#ff6600"` 형태) 하나만 담은 객체로 돌아옵니다. 사용자가 선택을 취소하면 프로미스가 reject되므로 `catch`로 조용히 넘어가면 됩니다. 2024년 기준 Chrome·Edge 계열에서만 지원되고 Safari·Firefox는 지원하지 않으므로, `window.EyeDropper` 존재 여부를 먼저 확인해 미지원 브라우저에서는 기존 `<input type="color">`로 자연스럽게 폴백하도록 구성하는 것이 안전합니다.
