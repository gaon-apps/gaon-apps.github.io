# GAON

Android 앱 개발사 가온(GAON)의 정적 웹사이트입니다. 공식 영문명은 GA-ON입니다. 빌드나 패키지 설치가 필요 없습니다. 문의는 <sin47tyo@gmail.com>으로 받습니다. 정책 시행일은 2026-12-27입니다.

## GitHub Pages

1. [저장소](https://github.com/gaon-apps/gaon-apps.github.io)의 Settings → Pages → Build and deployment에서 Deploy from a branch를 선택합니다.
2. `main` 브랜치와 `/ (root)`를 선택하고 Save를 누릅니다. 빈 `.nojekyll`은 그대로 둡니다.
3. 배포 완료 후 [홈](https://gaon-apps.github.io/), [개인정보처리방침](https://gaon-apps.github.io/privacy.html), [이용약관](https://gaon-apps.github.io/terms.html), [고객지원](https://gaon-apps.github.io/support.html)이 열리는지 확인합니다.

## 소유권 확인

1. [Search Console](https://search.google.com/search-console)에 URL 접두어 속성 `https://gaon-apps.github.io/`을 추가하고 HTML 태그 방식을 선택합니다.
2. [index.html](./index.html)의 `{{GSC_VERIFICATION_CODE}}`만 발급 태그의 content 값으로 교체합니다. 태그 전체를 붙여 넣지 않습니다.
3. 커밋과 푸시 후 배포된 홈의 페이지 소스에서 태그를 확인하고 Search Console에서 인증합니다. 인증 후에도 태그를 유지하고 `sitemap.xml`을 제출합니다.
4. Play Console에서 개발자 웹사이트 확인을 요청하면 같은 URL을 입력하고 해당 속성의 소유자 계정으로 연결 요청을 확인합니다.

## AdMob

1. AdMob의 앱 → 모든 앱 보기 → app-ads.txt에서 계정에 발급된 행을 확인합니다. [app-ads.txt](./app-ads.txt)의 `{{ADMOB_PUBLISHER_ID}}`를 `pub-`로 시작하는 실제 게시자 ID로 교체합니다. 주석과 판매자 행 두 곳 모두 바꾸고 UTF-8 무BOM 및 LF를 유지합니다.
2. 푸시와 배포 후 [루트 파일](https://gaon-apps.github.io/app-ads.txt)이 로그인 없이 HTTP 200으로 열리고 판매자 행이 AdMob과 일치하는지 확인합니다.
3. Google Play 스토어 등록정보의 개발자 웹사이트에 `https://gaon-apps.github.io/`을 등록합니다. 공개 앱 페이지에서 링크를 확인한 후 AdMob의 app-ads.txt 상태에서 재확인을 요청합니다.

## 출시 전 점검

- [홈](./index.html)의 예시 앱 카드를 실제 앱 정보와 Google Play 링크로 교체합니다. 앱에 맞춰 광고 SDK, 백업, 보관 기간, 결제 및 복원 동작을 확인한 뒤 정책과 Play 데이터 보안 답변을 일치시킵니다.
- 삭제 안내 주소는 `https://gaon-apps.github.io/support.html#data-deletion`입니다. 계정을 도입하면 계정 삭제 절차도 추가합니다.
- 자체 도메인 전환 시 [CNAME.example](./CNAME.example)을 참고해 Pages와 DNS를 설정합니다. 각 HTML의 canonical, sitemap.xml, robots.txt, 스토어 웹사이트를 갱신하고 소유권과 app-ads.txt를 다시 확인합니다.

[GitHub Pages 설정](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Search Console 인증](https://support.google.com/webmasters/answer/9008080) · [AdMob 설정](https://support.google.com/admob/answer/9363762) · [Google 모바일 광고 SDK 데이터 안내](https://developers.google.com/admob/android/privacy/play-data-disclosure)
