## 💤 개인 status

- 박상신 : 짱좋음
- 양예진: 아직도 주말모드,,,,
- 윤석주: 졸려요 ㅠ
- 박승환: 제일 많이 잠

## 👜 금일 코어 타임 개인 스케줄

- 윤석주 : 17:40 개인 일정.

## 🤫 질문 사항

## 부캠 일정

- 19:00~ 20:00 현업이야기

## 📌 오늘 할일.

- 프로젝트 구조 확립
- package.json 관리법 정하기 (FE ,BE)
    - yarn workspace
    - 배포 할 때 큰 상관이 없어서 따로 하는게 좋을듯
- 웹팩, 바벨 설정
- nginx, node

## 🤔 논의

- 프론트 + 백 함께 서버 1개? 따로?
    - 함께 쓸 때 프로세스 효율이 좋다
    - 따로 쓰면 로드벨런싱에서 이점?
    - nginx 활용?

    [4. 웹 서버의 기능, 종류,역할 / WAS란, 종류, 웹서버와의 차이점 / DBMS / 미들웨어](https://0ver-grow.tistory.com/134)

    [왜 React와 서버 사이드 렌더링인가?](https://subicura.com/2016/06/20/server-side-rendering-with-react.html)

    - 포트 하나만 둔다면, 없는 주소로 들어왔을 때 어떻게 404를 보낼것인가?

        ```jsx
        app.use('/', (req, res) => {
            res.sendFile(path.resolve(__dirname, './public/index.html'));
        });
        ```

    ⇒ 서버는 따로따로, 멘토님들에게 자문을 살짝 끼얹기 👏
## 💻  오늘 할 일

- 자동화 배포 스크립트 작성 ⇒ nginx 사용법  ✅
- 서버쪽 개발환경 구축 (배포해서 hello world는 띄워야하니까?) ✅
- 프로젝트 구조 만들고 ✅
    - FE : react ( creat-react-app ) 사용해서 프로젝트 생성하기✅
    - BE : koa (hello world 출력 api)✅
- webpack, babel ✅
- eslint, prettier ✅
- husky 설정 ✅
- issue  ✅, PR template✅
- 자동 리뷰어 설정 ✅