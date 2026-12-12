# React Security

- [토큰 쿠키 방식](#토큰-쿠키-방식)
- [withCredentials](#withcredentials)
- [axios 인터셉터](#axios-인터셉터)
- [로그인과 로그아웃](#로그인과-로그아웃)
- [서버 보안 설정](#서버-보안-설정)
- [참고 문서](#참고-문서)

<br>

---

### 토큰 쿠키 방식

> 로그인하면 서버가 JWT access-token을 HttpOnly 쿠키로 내려 준다.

- JavaScript가 읽지 못해 XSS로 훔치기 어렵다.
- 브라우저가 자동으로 보내므로 React는 토큰을 저장하지 않는다.
- refresh-token은 Redis에 두고 만료되면 서버가 재발급한다.

---

### withCredentials

> 다른 출처와 쿠키를 주고받으려면 양쪽에 설정한다.

| 위치 | 설정 |
| --- | --- |
| axios | `withCredentials: true` |
| 서버 CORS | `allowCredentials(true)`, 출처는 `*` 대신 지정 |

---

### axios 인터셉터

> `axios.create`로 `baseURL`, `withCredentials`를 가진 인스턴스를 만들고 인터셉터를 단다.

| 인터셉터 | 하는 일 |
| --- | --- |
| 요청 | `/validate`로 로그인 확인 |
| 응답 | 401이면 로그인 화면 이동 |

<br>

- 예제 코드: [axios 설정](../RS07SecurityFn/src/api/axiosConfig.js)

---

### 로그인과 로그아웃

> 로그인은 아이디와 비밀번호를 JSON으로 보내고, 로그아웃은 refresh-token과 쿠키를 지운 뒤 로그인 화면으로 간다. 사용자 정보 화면은 쿠키의 JWT로 조회한다.

<br>

- 예제 코드: [로그인](../RS07SecurityFn/src/components/Login.jsx), [회원가입](../RS07SecurityFn/src/components/Join.jsx), [로그아웃](../RS07SecurityFn/src/components/Logout.jsx), [메인](../RS07SecurityFn/src/components/Main.jsx), [사용자](../RS07SecurityFn/src/components/User.jsx), [App.js](../RS07SecurityFn/src/App.js)

---

### 서버 보안 설정

> 서버는 무상태 설정, JWT 필터, 로그인과 로그아웃 핸들러, 401과 403 JSON 응답으로 구성한다.

`RS07Practice...`는 실습, `Ref`는 참고 폴더다.

<br>

- 예제 코드: [보안 설정](../RS07SecurityBn/src/main/java/com/example/demo/config/SecurityConfig.java), [토큰 제공자](../RS07SecurityBn/src/main/java/com/example/demo/config/auth/jwt/JWTTokenProvider.java), [토큰 인증 필터](../RS07SecurityBn/src/main/java/com/example/demo/config/auth/jwt/JWTAuthorizationFilter.java), [로그인 성공](../RS07SecurityBn/src/main/java/com/example/demo/config/auth/handler/CustomLoginSuccessHandler.java), [전역 예외 처리](../RS07SecurityBn/src/main/java/com/example/demo/config/auth/exception/GlobalExceptionHandler.java), [REST 컨트롤러](../RS07SecurityBn/src/main/java/com/example/demo/controller/UserRestController.java), [Redis 설정](../RS07SecurityBn/src/main/java/com/example/demo/config/auth/redis/RedisConfig.java)

---

### 참고 문서

> 서버 설명(`GuideBackend.md`)과 화면 안내(`GuideFrontend.html`)가 있다.

<br>

- 예제 코드: [백엔드 가이드](../RS07SecurityGuide/GuideBackend.md) `강의 자료`, [프론트엔드 가이드](../RS07SecurityGuide/GuideFrontend.html)
