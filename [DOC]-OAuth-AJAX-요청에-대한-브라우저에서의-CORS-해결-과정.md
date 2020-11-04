`OAuth` 구현 시 AJAX 요청을 보낸 후 json의 형태로 클라이언트에 받아오려고 하면 `redirect callback URL` 때문에 브라우저의 `CORS` 문제가 발생합니다.

### 처음 생각해본 해결 방법
서버에서 직접 리다이렉트 시켜 cors 문제를 회피하는 방법
-> 하지만 이 방법 역시 ajax 요청으로 데이터를 기다리는 것이 아니기 때문에 데이터를 받아 local storage 에 저장하는데에 문제가 생겼습니다. 

### 문제 해결을 위한 두 가지 방법
1. 쿠키 값으로 토큰 저장하기
쿠키 값으로 토큰을 저장하고 매 요청마다 전달해주면 되지만
쿠키를 사용하는 것은 브라우저 스토리지보다 보안상 위험하다고 생각되어
다른 방법을 찾아봤습니다.

2. query string 사용하기
또 다른 방법은 `callback URL` 의 `params` 에 토큰 값을 저장한 뒤 
클라이언트에서 `query string` 을 통해 추출하는 방식을 사용하는 것입니다.

`react-router-dom` 과 함께 사용하면 됩니다 😄

[관련 stackoverflow 글](https://stackoverflow.com/questions/45870488/cors-issue-making-ajax-request-from-react-app-node-server-redirect-to-google)