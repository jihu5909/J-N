# J&N COMPANY — GitHub Pages

## 업로드할 파일 구조
- index.html
- assets/site.css
- assets/light.js
- assets/glass.webp

저장소의 최상위(root)에 `index.html`이 오도록 업로드하세요.
기존 파일을 덮어쓰거나 정리한 뒤 이 구조를 그대로 유지하면 됩니다.

## GitHub Pages
Repository → Settings → Pages → Build and deployment에서
Source를 `GitHub Actions`로 설정하세요.
기존 `.github/workflows/static.yml`이 Pages artifact 업로드 및 deploy-pages 작업을 수행한다면
워크플로 파일은 그대로 두어도 됩니다.

이 패키지는 원본 HTML의 잘못된 `J&N COMPANY_files` 경로를 수정했고,
다운로드 시 붙은 `.다운로드` 확장자를 제거했으며,
원본 미리보기 사이트 전용 Cloudflare challenge 코드와 숨김 iframe을 제거했습니다.
