# 한국 상급종합병원 안내 (GitHub Pages 배포용)

이 저장소는 단일 HTML 페이지 `index.html`로 구성되어 있으며, GitHub Pages로 바로 배포할 수 있습니다.

## 빠른 시작
1. GitHub에서 새 **Public** 저장소를 만듭니다. (예: `hospitals-kr`)
2. 이 저장소에 포함된 파일을 업로드합니다.
   - `index.html`
   - `.nojekyll` (빈 파일: Jekyll 비활성화 용도)
   - `README.md` (선택)
3. 저장소 **Settings → Pages** 진입
   - **Source**: *Deploy from a branch*
   - **Branch**: `main` / **Folder**: `/(root)` 선택 → **Save**
4. 잠시 후 사이트 주소가 생성됩니다. (예: `https://사용자명.github.io/저장소명/`)

## 커스텀 도메인(선택)
- 도메인을 보유하고 있다면, `Settings → Pages`에서 **Custom domain**을 지정하고 DNS에 CNAME을 설정하세요.
- 예: `www.example.com` → CNAME `사용자명.github.io`

## 참고
- `index.html` 한 파일만으로 동작합니다.
- `tel:` 링크는 모바일에서 바로 전화가 연결되며, PC에선 기본 전화 앱 설정에 따라 다를 수 있습니다.
- 수정 시 `index.html`만 교체하면 자동으로 재배포됩니다.
