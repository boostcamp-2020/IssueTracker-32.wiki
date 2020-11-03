## nginx로 리버스 프록시 구현하기

`nginx` 는 정적 파일을 제공해주기 위한 `웹 서버`입니다.
또한 `nginx` 를 사용하면 `프록시 서버` 역할도 수행할 수 있습니다.
![nginx](https://files.slack.com/files-pri/T019JFET9H7-F01E5TK957T/image_from_ios.jpg)
![nginx]()

저희 팀은 빌드된 `react` 프로젝트를 `nginx` 를 통해 제공하고
기타 `API` 요청은 모두 `nginx` 를 통해 프록시 되도록 구현하고자 합니다.

이제 `nginx` 를 통해 어떤 식으로 프록시 설정을 할 수 있는지 알아보겠습니다 😄

### nginx config
``` bash
server {
  listen 80;
  location / {
    root /home/leon6095/IssueTracker-32/client/build; # 실행할 파일들의 루트 위치
    index index.html; # index 파일 이름
    try_files $uri $uri/ /index.html;  # 어떤 url 로 요청이 오든 index.html 을 반환합니다.
  }
  location /api {
    rewrite /api/(.*) /$1 break; # 요청된 url 을 파싱해서 앞에 /api prefix 를 제거합니다
    proxy_pass http://localhost:3000; # 전달할 path
  }
}
```

### nginx control commands
``` bash
# nginx 시작
$ sudo systemctl start nginx
# nginx 정지
$ sudo systemctl stop nginx
# nginx 변경된 설정 불러오기
$ sudo systemctl reload nginx
# nginx 상태 확인
$ sudo systemctl status nginx

```

### pm2를 이용한 express app control commands
``` bash
# 프로세스 시작
$ pm2 start api-dist
# 프로세스 정지
$ pm2 stop api-dist
# 프로세스 다시 불러오기
$ pm2 reload api-dist
# 프로세스 삭제
$ pm2 delete api-dist
```


### `restart` vs `reload`
`restart` 를 할 경우 서버가 꺼졌다가 켜지기 때문에 
서버가 죽는 시간이 존재하지만 
`reload` 를 하면 설정 파일을 반영할 때 서버는 살아서 동작합니다. 💪


### 참고 자료
- https://codechacha.com/ko/deploy-react-with-nginx/
- https://real-dongsoo7.tistory.com/100
- https://stackoverflow.com/questions/45682278/express-api-backend-receiving-requests-but-not-responding-nginx
- https://javaexpert.tistory.com/1013
- https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/
- https://medium.com/harrythegreat/pm2-node-js-%EC%84%9C%EB%B2%84%EB%A5%BC-%EB%8D%94-%EC%89%BD%EA%B2%8C-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0-2-d03f6396139f