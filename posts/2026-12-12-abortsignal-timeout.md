## AbortSignal.timeout()으로 fetch 타임아웃 간단하게 처리하기

fetch 요청에 타임아웃을 걸려면 보통 AbortController를 만들고 setTimeout으로 abort()를 호출한 뒤, 요청이 끝나면 다시 clearTimeout까지 해줘야 했습니다. `AbortSignal.timeout()`은 이 과정을 한 줄로 줄여주는 정적 메서드로, 지정한 시간이 지나면 자동으로 TimeoutError와 함께 신호를 보냅니다.

```js
async function fetchWithTimeout(url) {
  try {
    const res = await fetch(url, { signal: AbortSignal.timeout(3000) });
    return await res.json();
  } catch (err) {
    if (err.name === 'TimeoutError') {
      console.error('3초 안에 응답이 오지 않았습니다.');
    }
    throw err;
  }
}
```

사용자가 직접 요청을 취소할 수도 있게 하려면, 여러 signal을 하나로 합쳐주는 `AbortSignal.any()`를 함께 쓰면 됩니다.

```js
const userController = new AbortController();
cancelButton.addEventListener('click', () => userController.abort());

fetch(url, {
  signal: AbortSignal.any([userController.signal, AbortSignal.timeout(5000)]),
});
```

- `clearTimeout`을 깜빡해서 생기는 타이머 누수 걱정이 없고, `err.name`으로 타임아웃(`TimeoutError`)과 사용자 취소(`AbortError`)를 구분해 다르게 처리할 수 있습니다.
- 두 메서드 모두 최신 브라우저에 구현되어 있지만, 오래된 환경을 지원해야 한다면 기존의 `AbortController` + `setTimeout` 조합으로 폴백하는 것이 안전합니다.
