## React

### 목차

- [Setup](#setup)
- [Jsx](#jsx)
- [Component](#component)
- [Event](#event)
- [Condition Rendering](#condition-rendering)
- [Route](#route)
- [Communication](#communication)
- [Layout](#layout)
- [Styling](#styling)
- [React Spring Boot](#react-spring-boot)
- [React Rest Api](#react-rest-api)
- [React Security](#react-security)

<br>

---

### React 개발 환경 만들기
- [Setup 이론](./Theory/01Setup.md)
    - [index.js](./R01Setup/src/index.js)
    - [App.js](./R01Setup/src/App.js)
    - [package.json](./R01Setup/package.json)
    - [index.html](./R01Setup/public/index.html)

### JSX와 컴포넌트, props
- [Jsx 이론](./Theory/02Jsx.md)
    - [기본 JSX](./R02Jsx/src/Ch02Jsx/C01Basic.jsx)
    - [사용자 정의 컴포넌트](./R02Jsx/src/Ch02Jsx/C02CustomComponent.jsx)
    - [App.js](./R02Jsx/src/App.js)
    - [이벤트 기초](./R02Jsx/src/Ch02Jsx/C03Event.jsx)
    - [JSX 연습문제](./R02JsxEx/src/Ch02Jsx/C02Ex.jsx)
    - [App.js](./R02JsxEx/src/App.js)

### state와 useEffect
- [Component 이론](./Theory/03Component.md)
    - [MyComponent](./R03Component/src/Ch03Component/MyComponent.jsx)
    - [App.js](./R03Component/src/App.js)
    - [컴포넌트 연습문제](./R03ComponentEx/src/Ch03Component/C03Ex.jsx)

### 이벤트 처리
- [Event 이론](./Theory/04Event.md)
    - [onClick](./R04Event/src/Ch04Event/C01OnClick.jsx)
    - [마우스](./R04Event/src/Ch04Event/C02OnMouse.jsx)
    - [키보드](./R04Event/src/Ch04Event/C03OnKey.jsx)
    - [onChange](./R04Event/src/Ch04Event/C04OnChange.jsx)
    - [onSubmit](./R04Event/src/Ch04Event/C05OnSubmit.jsx)
    - [onScroll](./R04Event/src/Ch04Event/C06OnScroll.jsx)
    - [App.js](./R04Event/src/App.js)
    - [이벤트 연습문제](./R04EventEx/src/Ch04EventEx/C04Ex.jsx)

### 조건부 렌더링
- [Condition Rendering 이론](./Theory/05ConditionRendering.md)
    - [if 문](./R05ConditionRendering/src/Ch05ConditionRendering/Component01.jsx)
    - [삼항 연산자](./R05ConditionRendering/src/Ch05ConditionRendering/Component02.jsx)
    - [&& 연산자](./R05ConditionRendering/src/Ch05ConditionRendering/Component03.jsx)
    - [App.js](./R05ConditionRendering/src/App.js)
    - [조건부 렌더링 연습문제](./R05ConditionRenderingEx/src/Ch05ConditionRenderingEx/C05Ex.jsx)

### 라우팅과 값 전달
- [Route 이론](./Theory/06Route.md)
    - [App.js](./R06Route/src/App.js)
    - [Home](./R06Route/src/Ch06Route/Home.jsx)
    - [쿼리 스트링](./R06Route/src/Ch06Route/About.jsx)
    - [경로 변수](./R06Route/src/Ch06Route/Contact.jsx)
    - [라우트 연습문제](./R06RouteEx/src/Ch06RouteEx/C06Ex.jsx)

### 컴포넌트 통신과 Context API
- [Communication 이론](./Theory/07Communication.md)
    - [부모](./R07Communication/src/Ch07Communication/Props/Parent.jsx)
    - [자식](./R07Communication/src/Ch07Communication/Props/Son.jsx)
    - [Context 생성](./R07Communication/src/Ch07Communication/ContextAPI/Context.jsx)
    - [Provider](./R07Communication/src/Ch07Communication/ContextAPI/Provider.jsx)
    - [App.js](./R07Communication/src/App.js)
    - [통신 연습문제](./R07CommunicationEx/src/Ch07CommunicationEx/C07Ex.jsx)

### 레이아웃 컴포넌트
- [Layout 이론](./Theory/08Layout.md)
    - [레이아웃](./R08Layout/src/layouts/Layout.jsx)
    - [헤더](./R08Layout/src/layouts/Header.jsx)
    - [상단 헤더](./R08Layout/src/layouts/TopHeader.jsx)
    - [메뉴](./R08Layout/src/layouts/Nav.jsx)
    - [사이드바](./R08Layout/src/layouts/Aside.jsx)
    - [본문 영역](./R08Layout/src/layouts/Section.jsx)
    - [푸터](./R08Layout/src/layouts/Footer.jsx)
    - [Home 페이지](./R08Layout/src/pages/Home.jsx)
    - [About 페이지](./R08Layout/src/pages/About.jsx)
    - [App.js](./R08Layout/src/App.js)
    - [레이아웃 CSS](./R08Layout/src/layouts/css/Layout.css)
    - [레이아웃 연습문제](./R08LayoutEx/src/Ch08LayoutEx/C08Ex.jsx)

### 스타일 적용 방법
- [Styling 이론](./Theory/09Styling.md)
    - [기본 스타일링](./R09Styling/src/Ch09Styling/Basic.jsx)
    - [CSS](./R09Styling/src/Ch09Styling/Basic.css)
    - [App.js](./R09Styling/src/App.js)
    - [SCSS 컴포넌트](./R09Styling/src/Ch09Styling/ScssTest.jsx)
    - [SCSS](./R09Styling/src/Ch09Styling/ScssTest.scss)
    - [React Bootstrap](./R09Styling/src/Ch09Styling/ReactBsComponent.jsx)
    - [SCSS](./R09Styling/src/Ch09Styling/ReactBsComponent.scss)
    - [스타일링 연습문제](./R09StylingEx/src/Ch09Styling/C09Ex.jsx)
    - [연습문제 CSS](./R09StylingEx/src/Ch09Styling/C09Ex.css)
    - [연습문제 SCSS](./R09StylingEx/src/Ch09Styling/C09Ex.scss)
    - [풀이](./R09StylingEx/src/Ch09Styling/C09Ex답.jsx)

### React와 Spring Boot 연동
- [React Spring Boot 이론](./Theory/10ReactSpringBoot.md)
    - [서버 파라미터 컨트롤러](./RS01ParamBn/src/main/java/com/example/app/controller/ParamController.java)
    - [화면 파라미터 전송](./RS01ParamFn/src/components/param.jsx)
    - [App.js](./RS01ParamFn/src/App.js)
    - [서버 메모 컨트롤러](./RS02ValidationBn/src/main/java/com/example/app/controller/MemoController.java)
    - [서버 메모 DTO](./RS02ValidationBn/src/main/java/com/example/app/domain/dto/MemoDto.java)
    - [화면 메모 입력](./RS02ValidationFn/src/components/Memo.jsx)
    - [서버 메모 컨트롤러](./RS03ExceptionBn/src/main/java/com/example/demo/controller/MemoController.java)
    - [화면 오류 화면](./RS03ExceptionFn/src/components/Exception.jsx)
    - [화면 목록](./RS03ExceptionFn/src/components/memo/List.jsx)
    - [화면 입력](./RS03ExceptionFn/src/components/memo/Post.jsx)
    - [App.js](./RS03ExceptionFn/src/App.js)
    - [서비스](./RS04JpaBn/src/main/java/com/example/demo/domain/service/MemoServiceImpl.java)
    - [엔티티](./RS04JpaBn/src/main/java/com/example/demo/domain/entity/Memo.java)
    - [Repository](./RS04JpaBn/src/main/java/com/example/demo/domain/repository/MemoRepository.java)
    - [DataSource 설정](./RS04JpaBn/src/main/java/com/example/demo/config/DataSourceConfig.java)
    - [JPA 설정](./RS04JpaBn/src/main/java/com/example/demo/config/JpaConfig.java)
    - [트랜잭션 설정](./RS04JpaBn/src/main/java/com/example/demo/config/TxConfig.java)
    - [화면 입력](./RS04JpaFn/src/components/memo/Post.jsx)
    - [서버 업로드 컨트롤러](./RS05UploadBn/src/main/java/com/example/demo/controller/UpDownloadController.java)
    - [서버 멀티파트 설정](./RS05UploadBn/src/main/java/com/example/demo/config/MultipartConfig.java)
    - [서버 웹 MVC 설정](./RS05UploadBn/src/main/java/com/example/demo/config/WebMvcConfig.java)
    - [화면 업로드](./RS05UploadFn/src/components/updownload/Upload.jsx)
    - [화면 목록과 다운로드](./RS05UploadFn/src/components/updownload/List.jsx)
    - [App.js](./RS05UploadFn/src/App.js)
    - [서버 컨트롤러](./RS00TodoBn/src/main/java/com/example/demo/controller/TodoController.java)
    - [서버 DTO](./RS00TodoBn/src/main/java/com/example/demo/domain/dto/TodoDto.java)
    - [화면 API](./RS00TodoFn/src/api/todoApi.js)
    - [화면 등록](./RS00TodoFn/src/components/todo/TodoAdd.jsx)
    - [화면 목록](./RS00TodoFn/src/components/todo/TodoList.jsx)
    - [화면 오류](./RS00TodoFn/src/components/ErrorPage.jsx)
    - [App.js](./RS00TodoFn/src/App.js)

### 외부 API 호출
- [React Rest Api 이론](./Theory/11ReactRestApi.md)
    - [서버 공공데이터 컨트롤러](./RS06RestfulApiBn/src/main/java/com/example/demo/controller/OpenDataAPIController.java)
    - [화면 공공데이터](./RS06RestfulApiFn/src/components/restful/OpenData.jsx)
    - [서버 카카오 컨트롤러](./RS06RestfulApiBn/src/main/java/com/example/demo/controller/KakaoRestfulAPIController.java)
    - [화면 카카오](./RS06RestfulApiFn/src/components/restful/Kakao.jsx)
    - [App.js](./RS06RestfulApiFn/src/App.js)

### 토큰 쿠키 인증
- [React Security 이론](./Theory/12ReactSecurity.md)
    - [axios 설정](./RS07SecurityFn/src/api/axiosConfig.js)
    - [로그인](./RS07SecurityFn/src/components/Login.jsx)
    - [회원가입](./RS07SecurityFn/src/components/Join.jsx)
    - [로그아웃](./RS07SecurityFn/src/components/Logout.jsx)
    - [메인](./RS07SecurityFn/src/components/Main.jsx)
    - [사용자](./RS07SecurityFn/src/components/User.jsx)
    - [App.js](./RS07SecurityFn/src/App.js)
    - [보안 설정](./RS07SecurityBn/src/main/java/com/example/demo/config/SecurityConfig.java)
    - [토큰 제공자](./RS07SecurityBn/src/main/java/com/example/demo/config/auth/jwt/JWTTokenProvider.java)
    - [토큰 인증 필터](./RS07SecurityBn/src/main/java/com/example/demo/config/auth/jwt/JWTAuthorizationFilter.java)
    - [로그인 성공](./RS07SecurityBn/src/main/java/com/example/demo/config/auth/handler/CustomLoginSuccessHandler.java)
    - [전역 예외 처리](./RS07SecurityBn/src/main/java/com/example/demo/config/auth/exception/GlobalExceptionHandler.java)
    - [REST 컨트롤러](./RS07SecurityBn/src/main/java/com/example/demo/controller/UserRestController.java)
    - [Redis 설정](./RS07SecurityBn/src/main/java/com/example/demo/config/auth/redis/RedisConfig.java)
    - [백엔드 가이드](./RS07SecurityGuide/GuideBackend.md) `강의 자료`
    - [프론트엔드 가이드](./RS07SecurityGuide/GuideFrontend.html)
