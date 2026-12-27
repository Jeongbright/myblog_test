## FileReader API로 이미지 업로드 미리보기 만들기

파일 입력 필드에서 사용자가 이미지를 선택했을 때, 서버에 업로드하기 전에 미리보기를 보여주고 싶을 때가 많습니다. 서버 왕복 없이 브라우저 내장 FileReader API만으로 바로 구현할 수 있습니다.

```html
<input type="file" accept="image/*" id="fileInput">
<img id="preview" alt="미리보기">
```

```javascript
const input = document.getElementById('fileInput');
const preview = document.getElementById('preview');

input.addEventListener('change', () => {
  const file = input.files[0];
  if (!file) return;

  const reader = new FileReader();
  reader.onload = (e) => {
    preview.src = e.target.result;
  };
  reader.readAsDataURL(file);
});
```

`readAsDataURL()`은 파일을 base64로 인코딩된 data URL로 변환해 `onload` 콜백의 `e.target.result`에 담아줍니다. 이 값을 `<img>`의 `src`에 바로 넣으면 서버 업로드 없이 미리보기가 완성됩니다.

여러 파일을 한 번에 처리할 때는 각 파일마다 reader 인스턴스를 새로 만들어야 합니다. 하나의 reader를 재사용하면 이전 파일의 읽기가 끝나기 전에 다음 파일을 읽어 결과가 뒤섞일 수 있습니다. data URL 대신 `URL.createObjectURL(file)`을 쓰면 base64 인코딩 과정 없이 더 빠르게 미리보기를 만들 수 있지만, 사용이 끝나면 `URL.revokeObjectURL()`로 메모리를 직접 해제해줘야 하는 차이가 있습니다.
