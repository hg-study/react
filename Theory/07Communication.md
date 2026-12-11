# Communication

- [데이터 흐름](#데이터-흐름)
- [부모에서 자식 전달](#부모에서-자식-전달)
- [자식에서 부모 전달](#자식에서-부모-전달)
- [Context API](#context-api)
- [연습문제](#연습문제)

<br>

---

### 데이터 흐름

> React의 데이터는 부모에서 자식으로 흐른다(단방향).

자식이 부모 값을 바꾸려면 부모가 준 함수를 호출한다. 여러 단계로 내려 주는 일(prop drilling)은 Context로 줄인다.

---

### 부모에서 자식 전달

> 부모가 `<Son user={name} />`처럼 내려 주고 자식은 읽기만 한다.

props를 `useState` 초기값으로 쓰면 부모 값이 바뀌어도 따라가지 않는다.

---

### 자식에서 부모 전달

> 부모가 state를 바꾸는 콜백을 props로 주면 자식이 호출하며 값을 넘긴다.

<br>

```jsx
// 부모
<Son user={name} handleChangeParentName={handleChangeName} />
// 자식
const handleClick = () => handleChangeParentName(name);
```

<br>

- 예제 코드: [부모](../R07Communication/src/Ch07Communication/Props/Parent.jsx), [자식](../R07Communication/src/Ch07Communication/Props/Son.jsx)

---

### Context API

> Context API는 props 없이 어디서나 공용 데이터(테마, 로그인, 언어)를 꺼내 쓰게 한다.

1. `createContext()`로 저장소 생성
2. `Provider`의 `value`에 데이터를 넣고 `children` 감싸기
3. `useContext(Context)`로 꺼내기

값이 바뀌면 사용하는 컴포넌트가 모두 다시 렌더링된다.

<br>

- 예제 코드: [Context 생성](../R07Communication/src/Ch07Communication/ContextAPI/Context.jsx), [Provider](../R07Communication/src/Ch07Communication/ContextAPI/Provider.jsx), [App.js](../R07Communication/src/App.js)

---

### 연습문제

> 값 전달, 콜백, Context 공유를 연습한다.

<br>

- 예제 코드: [통신 연습문제](../R07CommunicationEx/src/Ch07CommunicationEx/C07Ex.jsx)
