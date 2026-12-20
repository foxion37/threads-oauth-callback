# threads-oauth-callback

Threads API 앱을 만들 때 필요한 **OAuth 리디렉션(콜백) 주소**를 정적 페이지로 제공하는 저장소입니다.
서버 없이 GitHub Pages 같은 정적 호스팅에 올려 두고, Meta 개발자 앱 설정에 이 주소를 등록해 쓰는 용도입니다.

## 누구를 위한 것인가

- 개인 스크립트나 테스트용 앱으로 Threads API를 쓰고 싶은데, 콜백을 받을 서버가 따로 없는 개발자
- 인증 코드(authorization code)를 브라우저에서 바로 확인·복사해 수동으로 토큰 교환을 하고 싶은 경우

## 들어 있는 페이지

| 경로 | 역할 |
| --- | --- |
| `/` (`index.html`) | OAuth 콜백. 쿼리의 `code`를 읽어 화면에 보여주고 복사 버튼을 제공합니다. Threads가 코드 끝에 붙이는 `#_`는 제거합니다. `error`가 오면 에러 내용을 표시합니다. |
| `/deauthorize/` | 앱 연결 해제(Deauthorize) 콜백 URL 자리. "OK"만 표시합니다. |
| `/delete/` | 데이터 삭제 요청 콜백 URL 자리. "OK"만 표시합니다. |

`deauthorize`와 `delete` 페이지는 앱 설정에 URL을 채우기 위한 자리표시자입니다. Meta가 보내는 요청을 실제로 처리하지는 않습니다.

## 사용 방법

1. 이 저장소를 포크하거나 그대로 GitHub Pages로 배포합니다.
   (Settings → Pages → Branch: `main`, 폴더: `/ (root)`)
2. 배포된 주소를 Meta 개발자 앱의 Threads API 설정에 등록합니다.
   - 리디렉션 콜백 URL: `https://<사용자명>.github.io/threads-oauth-callback/`
   - 제거(Uninstall) 콜백 URL: `https://<사용자명>.github.io/threads-oauth-callback/deauthorize/`
   - 삭제 콜백 URL: `https://<사용자명>.github.io/threads-oauth-callback/delete/`
3. Threads 인증 URL을 열어 로그인·승인하면 이 페이지로 돌아오고, 화면에 인증 코드가 표시됩니다.
4. 코드를 복사해 1시간 안에 access token으로 교환합니다. (토큰 교환은 이 저장소 밖에서 직접 합니다.)

## 주의할 점

- 이 페이지는 인증 코드를 화면에 표시하기만 하고 어디로도 보내지 않습니다. 다만 코드는 브라우저 주소창과 방문 기록에 남으니 공용 컴퓨터에서는 주의하세요.
- 앱 시크릿이나 access token은 이 저장소에 넣지 마세요. 공개 저장소입니다.
- 빌드나 의존성은 없습니다. HTML 파일 세 개가 전부입니다.
