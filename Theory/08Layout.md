# Layout

- [레이아웃 컴포넌트](#레이아웃-컴포넌트)
- [children](#children)
- [페이지 구성](#페이지-구성)
- [CSS 배치](#css-배치)
- [연습문제](#연습문제)

<br>

---

### 레이아웃 컴포넌트

> 레이아웃 컴포넌트는 헤더, 푸터, 사이드바처럼 모든 페이지가 쓰는 틀이다.

틀은 `layouts`, 페이지는 `pages` 폴더에 둔다.

---

### children

> 태그 사이의 내용은 `children`으로 전달된다.

`Layout`은 `children`을 `Section`에 넣고, `isShowAside`로 사이드바 표시를 정한다.

<br>

```jsx
const Layout = ({children, isShowAside}) => (
  <div className="wrapper">
    <Header />
    <main>{isShowAside && <Aside />}<Section>{children}</Section></main>
    <Footer />
  </div>
)
```

<br>

- 예제 코드: [레이아웃](../R08Layout/src/layouts/Layout.jsx), [헤더](../R08Layout/src/layouts/Header.jsx), [상단 헤더](../R08Layout/src/layouts/TopHeader.jsx), [메뉴](../R08Layout/src/layouts/Nav.jsx), [사이드바](../R08Layout/src/layouts/Aside.jsx), [본문 영역](../R08Layout/src/layouts/Section.jsx), [푸터](../R08Layout/src/layouts/Footer.jsx)

---

### 페이지 구성

> `App`에서 주소와 페이지를 연결하고, 각 페이지는 `Layout`으로 감싼다. 메뉴는 `Link`로 이동한다.

<br>

- 예제 코드: [Home 페이지](../R08Layout/src/pages/Home.jsx), [About 페이지](../R08Layout/src/pages/About.jsx), [App.js](../R08Layout/src/App.js)

---

### CSS 배치

> `main`을 `display: flex`로 두어 사이드바와 본문을 나란히 놓는다. `box-sizing: border-box`는 테두리와 안쪽 여백을 크기에 포함한다.

<br>

- 예제 코드: [레이아웃 CSS](../R08Layout/src/layouts/css/Layout.css)

---

### 연습문제

> 헤더, 사이드바, 본문, 푸터가 있는 레이아웃을 만든다.

<br>

- 예제 코드: [레이아웃 연습문제](../R08LayoutEx/src/Ch08LayoutEx/C08Ex.jsx)
