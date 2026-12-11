# Styling

- [스타일 적용 방법](#스타일-적용-방법)
- [인라인과 CSS 파일](#인라인과-css-파일)
- [SCSS](#scss)
- [React Bootstrap](#react-bootstrap)
- [연습문제](#연습문제)

<br>

---

### 스타일 적용 방법

| 방법 | 설명 |
| --- | --- |
| 인라인 `style` | 객체로 지정, 속성은 camelCase |
| CSS 파일 import | `import "./Basic.css"` 후 `className`으로 사용. 전체 앱에 적용되므로 부모 클래스로 범위를 좁힘 |
| SCSS | 선택자 중첩이 가능한 CSS 확장 문법. `sass` 설치 필요 |
| Bootstrap | 클래스 이름 또는 React Bootstrap 컴포넌트 |

---

### 인라인과 CSS 파일

> JSX의 속성은 `className`, `tabIndex`처럼 camelCase다. 부트스트랩 모달(`data-bs-*`)은 부트스트랩 JS가 있어야 동작한다.

<br>

- 예제 코드: [기본 스타일링](../R09Styling/src/Ch09Styling/Basic.jsx), [CSS](../R09Styling/src/Ch09Styling/Basic.css), [App.js](../R09Styling/src/App.js)

---

### SCSS

> SCSS는 선택자를 중첩해 쓸 수 있다.

`npm install sass`를 하면 `.scss`를 import해 쓴다.

<br>

```scss
.scss-component {
  h1 { background-color: orange; color: white; }
  ul { li { min-height: 50px; color: red; } }
}
```

<br>

- 예제 코드: [SCSS 컴포넌트](../R09Styling/src/Ch09Styling/ScssTest.jsx), [SCSS](../R09Styling/src/Ch09Styling/ScssTest.scss)

---

### React Bootstrap

> React Bootstrap은 부트스트랩을 컴포넌트로 쓰는 라이브러리다.

- `npm install bootstrap react-bootstrap`
- 색상은 `<Button variant="primary">`로 지정
- 스타일은 `@import '~bootstrap/scss/bootstrap'`

<br>

- 예제 코드: [React Bootstrap](../R09Styling/src/Ch09Styling/ReactBsComponent.jsx), [SCSS](../R09Styling/src/Ch09Styling/ReactBsComponent.scss)

---

### 연습문제

> CSS, SCSS, 인라인, React Bootstrap으로 카드와 목록 화면을 꾸민다. 풀이는 `C09Ex답.jsx`다.

<br>

- 예제 코드: [스타일링 연습문제](../R09StylingEx/src/Ch09Styling/C09Ex.jsx), [연습문제 CSS](../R09StylingEx/src/Ch09Styling/C09Ex.css), [연습문제 SCSS](../R09StylingEx/src/Ch09Styling/C09Ex.scss), [풀이](../R09StylingEx/src/Ch09Styling/C09Ex답.jsx)
