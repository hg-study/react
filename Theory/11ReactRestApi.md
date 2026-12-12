# React Rest Api

- [외부 API 호출](#외부-api-호출)
- [동기 요청과 비동기 요청](#동기-요청과-비동기-요청)
- [공공데이터](#공공데이터)
- [카카오 로그인](#카카오-로그인)

<br>

---

### 외부 API 호출

> 비밀 키가 필요한 외부 API는 Spring 서버가 호출하고 React는 그 서버를 호출한다.

React 코드는 브라우저에 그대로 내려가 키가 노출된다. 키는 설정 파일의 `YOUR_...`를 본인 값으로 바꾼다.

---

### 동기 요청과 비동기 요청

> 화면을 이동해야 하는 요청(카카오 로그인)은 링크로, 나머지(프로필, 날씨)는 axios로 보낸다.

---

### 공공데이터

> 화면이 서버에 요청하면 서버가 서비스 키를 붙여 공공데이터포털을 호출한다.

<br>

- 예제 코드: [서버 공공데이터 컨트롤러](../RS06RestfulApiBn/src/main/java/com/example/demo/controller/OpenDataAPIController.java), [화면 공공데이터](../RS06RestfulApiFn/src/components/restful/OpenData.jsx)

---

### 카카오 로그인

> 인가 코드 교환, 토큰 발급, 프로필 조회는 서버가 맡고 화면은 링크와 버튼으로 요청한다. 토큰을 서버 필드에 두는 것은 실습용이다.

<br>

- 예제 코드: [서버 카카오 컨트롤러](../RS06RestfulApiBn/src/main/java/com/example/demo/controller/KakaoRestfulAPIController.java), [화면 카카오](../RS06RestfulApiFn/src/components/restful/Kakao.jsx), [App.js](../RS06RestfulApiFn/src/App.js)
