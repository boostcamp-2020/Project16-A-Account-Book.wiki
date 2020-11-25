## 전략

→`GitHub Actions` 로 tag or push master 감지

→ 서버의 ssh 접속

→미리 생성한 배포 스크립트 실행.

→git pull origin master

→ front

→npm run build 

→ `nginx` 가 build 된 파일 경로 참조 하여 배포 됨

→ back 

→ npm run build (ts to js)

→ pm2 reload dist/index.js

## FE

`nginx` 를 이용하여 배포 전략.

```
server{
	listen {port}
	location / {
		root {directory path}
		index {target index file name : index.html}
		try_files $uri $uri/ /index.html;  
		// 리액트는 react-router-dom에서 url을 분석하므로 모든 경로를 index.html로 보냄
	}
}
```

## BE

`pm2` 를 사용하여 무중단 서버 배포 전략.