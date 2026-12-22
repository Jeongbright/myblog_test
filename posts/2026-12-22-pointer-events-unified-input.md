## Pointer Events로 마우스·터치·펜 입력 한 번에 처리하기

드래그 가능한 슬라이더나 커스텀 드로잉 캔버스를 만들 때 `mousedown`/`touchstart`를 각각 등록하고 좌표 추출 방식까지 따로 분기하는 경우가 많습니다. `PointerEvent`는 마우스, 터치, 펜 입력을 하나의 이벤트 모델로 통합해 이런 분기를 없애줍니다. 여기에 `setPointerCapture`를 더하면 포인터가 요소 바깥으로 빠르게 빠져나가도 이동·종료 이벤트를 놓치지 않습니다.

```js
const handle = document.querySelector('.drag-handle');

handle.addEventListener('pointerdown', (e) => {
  handle.setPointerCapture(e.pointerId);
  handle.addEventListener('pointermove', onMove);
});

handle.addEventListener('pointerup', (e) => {
  handle.releasePointerCapture(e.pointerId);
  handle.removeEventListener('pointermove', onMove);
});

function onMove(e) {
  // e.clientX/clientY는 마우스든 터치든 펜이든 동일하게 제공됩니다.
  handle.style.left = `${e.clientX}px`;
}
```

- `e.pointerType`으로 `'mouse'`, `'touch'`, `'pen'`을 구분할 수 있어, 입력 수단별로 다른 처리가 필요할 때만 분기하면 됩니다.
- `setPointerCapture`를 호출하면 포인터가 요소 밖으로 나가도 해당 요소가 이후 `pointermove`/`pointerup`을 계속 받으므로, 빠른 드래그 중 핸들을 "놓치는" 문제가 사라집니다.
- 터치 스크롤과 충돌하지 않으려면 드래그 대상에 `touch-action: none`을 함께 지정하는 것이 안전합니다. 브라우저의 기본 스크롤/핀치 제스처가 포인터 이벤트 처리를 가로채는 것을 막아줍니다.
- 모든 최신 브라우저가 지원하므로, 이제 새 드래그·그리기 인터랙션은 `mouse*`/`touch*` 대신 `pointer*` 이벤트로 바로 시작해도 됩니다.
