## Import Maps란

번들러 설정 없이 `import { debounce } from 'lodash-es'`처럼 **모듈 이름**으로 라이브러리를 불러오고 싶을 때 `<script type="importmap">`을 쓰면 됩니다. 브라우저가 이름을 실제 URL로 바꿔주기 때문에, CDN 경로를 코드 곳곳에 직접 적을 필요가 없습니다.

```html
<script type="importmap">
{
  "imports": {
    "lodash-es": "https://cdn.jsdelivr.net/npm/lodash-es@4.17.21/+esm",
    "chart.js": "https://cdn.jsdelivr.net/npm/chart.js@4/+esm"
  }
}
</script>

<script type="module">
  import { debounce } from 'lodash-es';
  import Chart from 'chart.js/auto';

  const onResize = debounce(() => console.log('resized'), 200);
  window.addEventListener('resize', onResize);
</script>
```

importmap은 반드시 모듈 스크립트보다 먼저, 그리고 같은 문서 안에 하나만 선언해야 동작합니다.

## 왜 유용한가

- CDN URL과 버전 번호가 코드 곳곳에 흩어지지 않고 importmap 한 곳에 모입니다. 버전을 올릴 때도 이 블록만 고치면 됩니다.
- 같은 모듈을 여러 파일에서 import해도 모듈 이름만 적으면 되므로 가독성이 좋아집니다.
- Chrome, Firefox, Safari 최신 버전은 네이티브로 지원하지만, 구형 브라우저까지 지원해야 한다면 es-module-shims 같은 폴리필을 함께 고려하세요.
