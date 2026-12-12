# React Spring Boot

- [화면과 서버 분리 구조](#화면과-서버-분리-구조)
- [CORS](#cors)
- [axios 파라미터 전송](#axios-파라미터-전송)
- [검증 오류 표시](#검증-오류-표시)
- [예외 처리와 화면 이동](#예외-처리와-화면-이동)
- [JPA 저장](#jpa-저장)
- [파일 업로드와 다운로드](#파일-업로드와-다운로드)
- [연습문제 Todo](#연습문제-todo)

<br>

---

### 화면과 서버 분리 구조

> React 화면(FN)과 Spring Boot 서버(BN)를 따로 실행하고 axios로 JSON을 주고받는다.

| 폴더 | 실행 |
| --- | --- |
| `RS번호이름Bn`(서버) | `./gradlew bootRun` |
| `RS번호이름Fn`(화면, 포트 3000) | `npm install`, `npm start` |

---

### CORS

> 브라우저는 출처가 다른 서버의 응답을 막으므로 서버에서 CORS를 허용한다.

컨트롤러에 `@CrossOrigin(origins = {"http://localhost:3000", "http://127.0.0.1:3000"})`를 붙인다. axios 주소는 서버 주소, 포트(8080/8085/8095)와 같아야 한다.

---

### axios 파라미터 전송

| 방식 | axios | 서버 |
| --- | --- | --- |
| 쿼리 스트링 | `get(url, { params: { name } })` | `@RequestParam` |
| 경로 변수 | ``get(`url/${id}`)`` | `@PathVariable` |
| JSON 본문 | `post(url, data, config)` | `@RequestBody` |

<br>

> `post(url, data, config)`의 두 번째는 본문, 세 번째는 설정이다.

`get`의 두 번째 인자는 설정이라 본문을 넣으면 전달되지 않는다. 실패 응답은 `err.response.data`에 있다.

<br>

- 예제 코드: [서버 파라미터 컨트롤러](../RS01ParamBn/src/main/java/com/example/app/controller/ParamController.java), [화면 파라미터 전송](../RS01ParamFn/src/components/param.jsx), [App.js](../RS01ParamFn/src/App.js)

---

### 검증 오류 표시

> 서버가 검증에 실패하면 `{필드: 메시지}`를 417로 돌려준다.

화면은 `catch`에서 `err.response.data`를 state에 넣고 `{message && message.id}`로 출력한다.

<br>

- 예제 코드: [서버 메모 컨트롤러](../RS02ValidationBn/src/main/java/com/example/app/controller/MemoController.java), [서버 메모 DTO](../RS02ValidationBn/src/main/java/com/example/app/domain/dto/MemoDto.java), [화면 메모 입력](../RS02ValidationFn/src/components/Memo.jsx)

---

### 예외 처리와 화면 이동

> 서버는 `@ExceptionHandler`로 상태코드와 메시지를 JSON 응답한다.

화면은 `useNavigate`로 `/exception`에 `state`를 넘기고, `useLocation().state`로 읽는다.

<br>

```jsx
.catch(err => navigate('/exception', { state: { message: err.response.data.message, status: err.response?.status } }))
```

<br>

- 예제 코드: [서버 메모 컨트롤러](../RS03ExceptionBn/src/main/java/com/example/demo/controller/MemoController.java), [화면 오류 화면](../RS03ExceptionFn/src/components/Exception.jsx), [화면 목록](../RS03ExceptionFn/src/components/memo/List.jsx), [화면 입력](../RS03ExceptionFn/src/components/memo/Post.jsx), [App.js](../RS03ExceptionFn/src/App.js)

---

### JPA 저장

> 검증한 DTO를 엔티티로 바꿔 `@Transactional` 서비스에서 저장한다.

`DataSource`(HikariCP)와 `JpaTransactionManager`를 Bean으로 등록한다. `YOUR_PASSWORD`는 본인 값으로 바꾼다.

<br>

- 예제 코드: [서비스](../RS04JpaBn/src/main/java/com/example/demo/domain/service/MemoServiceImpl.java), [엔티티](../RS04JpaBn/src/main/java/com/example/demo/domain/entity/Memo.java), [Repository](../RS04JpaBn/src/main/java/com/example/demo/domain/repository/MemoRepository.java), [DataSource 설정](../RS04JpaBn/src/main/java/com/example/demo/config/DataSourceConfig.java), [JPA 설정](../RS04JpaBn/src/main/java/com/example/demo/config/JpaConfig.java), [트랜잭션 설정](../RS04JpaBn/src/main/java/com/example/demo/config/TxConfig.java), [화면 입력](../RS04JpaFn/src/components/memo/Post.jsx)

---

### 파일 업로드와 다운로드

> 파일은 `FormData`에 담아 `multipart/form-data`로 보내고 서버는 `MultipartFile[]`로 받는다.

- 다운로드: `responseType: "blob"`, `URL.createObjectURL`, a 태그 클릭
- 서버: 파일 이름의 경로를 거르고 업로드 폴더 안인지 검사

<br>

- 예제 코드: [서버 업로드 컨트롤러](../RS05UploadBn/src/main/java/com/example/demo/controller/UpDownloadController.java), [서버 멀티파트 설정](../RS05UploadBn/src/main/java/com/example/demo/config/MultipartConfig.java), [서버 웹 MVC 설정](../RS05UploadBn/src/main/java/com/example/demo/config/WebMvcConfig.java), [화면 업로드](../RS05UploadFn/src/components/updownload/Upload.jsx), [화면 목록과 다운로드](../RS05UploadFn/src/components/updownload/List.jsx), [App.js](../RS05UploadFn/src/App.js)

---

### 연습문제 Todo

> 파라미터, 검증, 예외를 묶은 Todo 문제이며 서버는 완성되어 있다.

| 호출 | 전달 |
| --- | --- |
| 검색 | `params` |
| 상세 | 경로 변수 |
| 등록 | JSON 본문, 417이면 `errors`에 저장 |

<br>

- 예제 코드: [서버 컨트롤러](../RS00TodoBn/src/main/java/com/example/demo/controller/TodoController.java), [서버 DTO](../RS00TodoBn/src/main/java/com/example/demo/domain/dto/TodoDto.java), [화면 API](../RS00TodoFn/src/api/todoApi.js), [화면 등록](../RS00TodoFn/src/components/todo/TodoAdd.jsx), [화면 목록](../RS00TodoFn/src/components/todo/TodoList.jsx), [화면 오류](../RS00TodoFn/src/components/ErrorPage.jsx), [App.js](../RS00TodoFn/src/App.js)
