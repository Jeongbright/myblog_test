## CompressionStream으로 외부 라이브러리 없이 텍스트 압축하기

큰 JSON을 `localStorage`에 저장하거나 서버로 전송하기 전에 압축하고 싶을 때, pako 같은 패키지를 설치하지 않아도 브라우저에 내장된 `CompressionStream` / `DecompressionStream`으로 gzip 압축을 바로 쓸 수 있습니다. 둘 다 스트림 API라서 `Response` 객체와 조합하면 손쉽게 바이트로 변환됩니다.

```js
async function gzip(text) {
  const stream = new Blob([text]).stream()
    .pipeThrough(new CompressionStream('gzip'));
  const buf = await new Response(stream).arrayBuffer();
  return new Uint8Array(buf);
}

async function gunzip(bytes) {
  const stream = new Blob([bytes]).stream()
    .pipeThrough(new DecompressionStream('gzip'));
  return new Response(stream).text();
}
```

- `'gzip'` 외에 `'deflate'`, `'deflate-raw'` 포맷도 지원합니다. 서버와 주고받는 형식에 맞춰 고르면 됩니다.
- 결과는 바이너리(`Uint8Array`)이므로 `localStorage`처럼 문자열만 저장하는 곳에 넣으려면 base64로 한 번 더 인코딩해야 합니다.
- Chrome/Edge, Firefox 113+, Safari 16.4+에서 지원하며, 구형 브라우저 대응이 필요하면 폴리필 없이는 동작하지 않으니 기능 감지(`'CompressionStream' in window`) 후 폴백을 준비하세요.
