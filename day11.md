💤 개인 status 

- 박상신 : 굿굿
- 양예진: 월...요...일...
- 윤석주: 평범
- 박승환: 너무 추우다.

## 👜 금일 코어 타임 개인 스케줄

## 🤫 질문 사항

## 부캠 일정

- 13시: 마스터 클래스

## 📌 오늘 할일

- 윤석주 - 로그인시 메인페이지로 이동하도록 수정
    - backend에서 jwt가계부 타이틀, object id를 건네줌
    - 로컬 스토리지에 저장, mobx에 저장, url에 타이틀 넣기
    - 로그인 → 로딩페이지(jwt와 타이틀, objid 요청) → 메인페이지
- 박상신 - Mobx context API 안쓰는 패턴으로 수정, 달력페이지
- 승환 - 필터 드롭다운
- 예진 - pie chart svg 페이지

## 🤔 논의

- 페이지 URL
    - 기존 [xxx.xxx/](http://xxx.xxx/):objId
    - 개선 [xxx.xxx/가계부타이틀](http://xxx.xxx/가계부타이틀) (쿠키나 로컬스토리지로 key: title, value: objid 로 저장해두기)
- 폰트 사이즈에 반응을 해야 하는 경우 **em**을 쓰자

    ```jsx
    font-size : 1.5rem; 
    height : 1em;
    padding. margin 
    ```