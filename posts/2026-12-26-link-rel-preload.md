## link rel="preload"란

브라우저는 HTML을 파싱하면서 `<img>`나 `<link rel="stylesheet">` 같은 태그를 만나야 리소스를 요청합니다. 그런데 LCP(Largest Contentful Paint)에 쓰이는 히어로 이미지가 CSS의 `background-image`에 숨어 있거나, 폰트가 CSS 파일을 다 받아야 발견된다면 요청 시점이 그만큼 늦어집니다. `<link rel="preload">`는 이런 리소스를 HTML `<head>`에서 미리 선언해, 파서가 해당 태그를 아직 만나지 않았어도 다운로드를 먼저 시작하게 합니다.

```html
<link rel="preload" href="/fonts/brand.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/images/hero.avif" as="image">
```

`as` 속성은 필수에 가깝습니다. 리소스 타입에 맞는 우선순위를 브라우저에 알려주고, 캐시 키를 맞춰 중복 다운로드를 막아 주기 때문입니다. 폰트처럼 CORS 모드로 받는 리소스는 `crossorigin`도 함께 지정해야 하며, 빠뜨리면 preload와 실제 요청이 별개로 처리돼 두 번 받아오는 일이 생깁니다.

`rel="prefetch"`와 혼동하기 쉬운데, `preload`는 "이번 페이지에서 곧 쓸 리소스를 지금 당장 높은 우선순위로" 받는 것이고, `prefetch`는 "다음에 이동할 페이지에서 쓸 리소스를 유휴 시간에 낮은 우선순위로" 미리 받아두는 것입니다. 현재 페이지의 LCP 리소스에는 preload를, 다음 페이지로의 이동이 예상될 때는 prefetch를 쓰는 식으로 구분하면 됩니다. preload는 남용하면 오히려 진짜 중요한 리소스와 대역폭을 다투게 되므로, 페이지당 한두 개의 핵심 리소스에만 제한적으로 사용하는 것이 좋습니다.
