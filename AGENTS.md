# 프로젝트 작업 규칙

코드 작업을 시작하기 전에 이 문서와 관련 기존 파일 및 설정을 확인합니다. 요청에 필요한 부분만 수정합니다.

- HTML, CSS, JavaScript는 각각 별도 파일로 작성합니다.
- `index.html`과 `vite.config.js` 등 설정 파일은 프로젝트 루트에 둡니다. 애플리케이션 CSS와 JavaScript 파일은 `src`에 둡니다.
- HTML에서 `type="module"`로 JavaScript 진입 파일을 연결합니다. CSS는 JavaScript 진입 파일에서 import하여 Vite 빌드에 포함합니다.
- 외부 JavaScript 라이브러리는 `npm install`로 설치한 뒤 import합니다. CDN 방식은 사용하지 않습니다.
- Vite의 기본 진입점인 루트 `index.html`과 기본 출력 폴더인 `dist`를 사용합니다. 코드나 빌드 설정을 변경한 뒤 `npm run build`로 확인합니다.

## Netlify 배포

GitHub 저장소를 Netlify에 연결한 뒤 다음 값을 사용합니다.

| 항목 | 값 |
| --- | --- |
| Build command | `npm run build` |
| Publish directory | `dist` |
