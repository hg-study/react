# Route

- [라우팅](#라우팅)
- [설정](#설정)
- [Link](#link)
- [값 전달](#값-전달)
- [연습문제](#연습문제)

<br>

---

### 라우팅

> 라우팅은 주소에 따라 보여 줄 컴포넌트를 바꾸는 기능이다.

`react-router-dom`이 서버 요청 없이 화면을 바꾼다(`npm install react-router-dom`).

---

### 설정

> `BrowserRouter` 안의 `Routes`에 `Route`를 주소별로 쓴다.

`path`는 주소, `element`는 컴포넌트다. 경로 변수는 `:이름`이며 `?`를 붙이면 생략할 수 있다.

<br>

```jsx
<Router>
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/About" element={<About />} />
    <Route path="/Contact/:name?/:age?" element={<Contact />} />
  </Routes>
</Router>
```

<br>

- 예제 코드: [App.js](../R06Route/src/App.js), [Home](../R06Route/src/Ch06Route/Home.jsx)

---

### Link

> `<Link to="/About">`는 새로고침 없이 이동한다. `<a href>`는 서버에 다시 요청하므로 내부 이동에는 `Link`를 쓴다.

---

### 값 전달

> 주소로 값을 전달하는 방법은 두 가지다.

| 방식 | 예 | 읽기 |
| --- | --- | --- |
| 쿼리 스트링 | `/About?name=timo&age=100` | `useLocation().search`, `URLSearchParams` |
| 경로 변수 | `/Contact/hong/40` | `useParams()` |

<br>

- 예제 코드: [쿼리 스트링](../R06Route/src/Ch06Route/About.jsx), [경로 변수](../R06Route/src/Ch06Route/Contact.jsx)

---

### 연습문제

> 메뉴와 페이지를 만들고 두 방식으로 값을 전달한다.

<br>

- 예제 코드: [라우트 연습문제](../R06RouteEx/src/Ch06RouteEx/C06Ex.jsx)
