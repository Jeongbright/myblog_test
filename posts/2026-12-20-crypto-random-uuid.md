## crypto.randomUUID()로 외부 라이브러리 없이 고유 ID 생성하기

리스트 아이템 키, 폼 필드 id, 임시 파일명처럼 겹치지 않는 식별자가 필요할 때 `uuid` 같은 패키지를 설치하는 대신, 브라우저와 Node.js에 내장된 `crypto.randomUUID()`를 바로 쓸 수 있습니다. 버전 4(랜덤 기반) UUID 문자열을 인자 없이 즉시 반환합니다.

```js
const id = crypto.randomUUID();
// 'f47ac10b-58cc-4372-a567-0e02b2c3d479'

list.push({ id: crypto.randomUUID(), text: '할 일' });
```

- `window.crypto`가 아니라 전역 `crypto` 객체이므로 별도 import 없이 모던 브라우저와 Node 19 이상에서 바로 사용할 수 있습니다.
- 보안 컨텍스트(HTTPS 또는 `localhost`)에서만 동작합니다. `http://`로 배포된 사이트나 `file://`로 연 로컬 HTML에서는 `crypto.randomUUID`가 `undefined`일 수 있으니 주의하세요.
- 더 오래된 환경을 지원해야 한다면 `crypto.getRandomValues()`로 무작위 바이트를 직접 얻어 UUID 형식으로 조합하는 폴리필을 쓸 수 있습니다. 반대로 `Math.random()`으로 ID를 만드는 코드는 충돌 가능성과 예측 가능성 때문에 피하는 것이 좋습니다.
