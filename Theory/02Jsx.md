# Jsx

- [JSX](#jsx)
- [컴포넌트 만들기](#컴포넌트-만들기)
- [props](#props)
- [반복 출력과 key](#반복-출력과-key)
- [export 방식](#export-방식)
- [이벤트 핸들러 기초](#이벤트-핸들러-기초)
- [연습문제](#연습문제)

<br>

---

### JSX

> JSX는 자바스크립트 안에 태그를 쓰는 문법이며, 컴포넌트는 JSX를 반환하는 함수다.

- 컴포넌트 이름은 대문자로 시작한다.
- `{}` 안에는 자바스크립트 표현식을 쓴다.
- 최상위 요소는 하나이며 여러 개는 `<></>`(Fragment)로 감싼다.
- `class`는 `className`, `for`는 `htmlFor`, 속성은 camelCase다.

---

### 컴포넌트 만들기

> 함수형 컴포넌트는 화살표 함수나 `function`으로 만든다.

`export`해서 `import`하고 `<Element1 />`처럼 쓴다.

<br>

```jsx
export const Element1 = () => { return <h2>HELLO WORLD - 1</h2> }
export function Element2() { return <h2>HELLO WORLD - 2</h2> }
```

<br>

- 예제 코드: [기본 JSX](../R02Jsx/src/Ch02Jsx/C01Basic.jsx), [사용자 정의 컴포넌트](../R02Jsx/src/Ch02Jsx/C02CustomComponent.jsx), [App.js](../R02Jsx/src/App.js)

---

### props

> props는 부모가 자식에게 넘기는 읽기 전용 값이다.

`<Element3 auth="ROLE_USER" name="홍길동" />`으로 넘기고 자식은 `({auth, name})`으로 받는다.

---

### 반복 출력과 key

> 배열의 `map`으로 요소를 나열하며 각 요소에는 `key`가 필요하다.

React는 `key`로 바뀐 항목을 구별한다. 순서가 바뀌는 목록에는 고유한 id를 쓴다.

---

### export 방식

| 방식 | 선언 | 가져오기 |
| --- | --- | --- |
| 이름 있는 export | `export const A = ...` | `import {A} from "./파일"` (이름이 같아야 함) |
| default export | `export default A` | `import 마음대로 from "./파일"` (파일당 하나) |

---

### 이벤트 핸들러 기초

> 이벤트는 `onClick` 같은 camelCase 속성에 함수를 넘겨 연결한다.

`onClick={handleClick()}`처럼 괄호를 붙이면 렌더링 때 실행된다. 첫 매개변수는 이벤트 객체이고 `e.target`은 이벤트가 난 요소다.

<br>

- 예제 코드: [이벤트 기초](../R02Jsx/src/Ch02Jsx/C03Event.jsx)

---

### 연습문제

> 상품 데이터로 props, 할인가 계산, 조건 출력, 목록 반복과 합계(`reduce`)를 연습한다.

<br>

- 예제 코드: [JSX 연습문제](../R02JsxEx/src/Ch02Jsx/C02Ex.jsx), [App.js](../R02JsxEx/src/App.js)
