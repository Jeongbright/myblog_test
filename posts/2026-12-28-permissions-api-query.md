## Permissions API로 권한 상태 미리 확인하기

카메라, 위치, 알림처럼 브라우저가 사용자 동의를 요구하는 기능은, 무작정 `getCurrentPosition()`이나 `Notification.requestPermission()`을 호출하기 전에 현재 권한 상태를 먼저 확인하는 게 좋습니다. 이미 거부된 상태라면 똑같은 팝업을 다시 띄우는 대신, 브라우저 설정에서 권한을 바꾸라는 안내로 분기할 수 있습니다.

```javascript
const status = await navigator.permissions.query({ name: 'geolocation' });

console.log(status.state); // 'granted' | 'denied' | 'prompt'

status.onchange = () => {
  console.log('권한 상태 변경:', status.state);
};
```

`query()`는 Promise를 반환하고, 결과로 받은 `PermissionStatus` 객체의 `state`는 `granted`, `denied`, `prompt` 중 하나입니다. `prompt`면 아직 사용자에게 묻지 않은 상태이므로 그때 실제 권한 요청 UI를 띄우고, `denied`면 브라우저 설정 변경을 안내하는 식으로 미리 UX를 다르게 구성할 수 있습니다. `onchange` 이벤트를 걸어두면 사용자가 주소창 자물쇠 아이콘 등에서 권한을 직접 바꾸는 순간도 감지할 수 있어, 페이지를 새로고침하지 않아도 관련 UI를 즉시 갱신할 수 있습니다.

다만 모든 권한 이름을 모든 브라우저가 지원하는 건 아닙니다. `geolocation`, `notifications`, `camera`, `microphone` 등은 Chrome/Edge에서 폭넓게 지원되지만, Safari는 Permissions API 자체를 지원하지 않습니다. 사용 전에 `'permissions' in navigator`로 존재 여부를 확인하고, 지원하지 않는 환경에서는 기존 방식(권한 요청 API를 바로 호출)으로 자연스럽게 폴백하도록 작성하세요.
