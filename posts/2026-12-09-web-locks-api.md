## Web Locks API로 여러 탭의 동시 요청 충돌 막기

같은 사이트를 여러 탭에서 열어두면, 토큰 갱신이나 캐시 동기화 같은 작업이 탭마다 동시에 실행되어 중복 요청이나 경쟁 상태(race condition)가 생기기 쉽습니다. `localStorage`에 플래그를 두고 폴링하는 방식 대신, 브라우저가 기본 제공하는 `navigator.locks`로 탭 간에도 통하는 락(lock)을 걸 수 있습니다.

```js
async function refreshTokenOnce() {
  await navigator.locks.request('refresh-token', async (lock) => {
    const token = localStorage.getItem('access-token');
    if (isExpired(token)) {
      const fresh = await fetchNewToken();
      localStorage.setItem('access-token', fresh);
    }
  });
}
```

- `navigator.locks.request(name, callback)`는 같은 이름의 락을 먼저 쥔 탭이 있으면, 콜백이 끝날 때까지 다른 탭의 요청을 자동으로 대기시킵니다. 따로 폴링하거나 `setTimeout`으로 재시도할 필요가 없습니다.
- 콜백이 반환하는 Promise가 settle되면 락은 자동으로 해제되므로, 수동으로 unlock을 호출할 코드가 없습니다.
- `{ mode: 'shared' }` 옵션을 주면 읽기 전용 작업은 여러 탭이 동시에 접근하도록 허용하고, 쓰기 작업에서만 배타적(`exclusive`, 기본값) 락을 걸 수 있습니다.
- `{ ifAvailable: true }`를 추가하면 락을 못 잡아도 기다리지 않고 콜백에 `null`을 넘겨 즉시 반환하므로, "이미 다른 탭이 처리 중이면 그냥 넘어가기" 같은 로직도 간단히 만들 수 있습니다.
