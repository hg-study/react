# Component

- [state](#state)
- [useEffect](#useeffect)
- [렌더링 흐름](#렌더링-흐름)
- [연습문제](#연습문제)

<br>

---

### state

> state는 컴포넌트가 기억하는 값이다.

- `const [count, setCount] = useState(1)`은 값과 변경 함수를 돌려준다.
- `setCount`로 바꾸면 다시 렌더링된다. 변수를 직접 바꾸면 화면이 그대로다.
- 변경은 비동기로 반영되어 바로 다음 줄에서는 이전 값이다.

<br>

```jsx
const [count, setCount] = useState(1);
const handleClick = () => setCount(count + 1);
```

<br>

- 예제 코드: [MyComponent](../R03Component/src/Ch03Component/MyComponent.jsx), [App.js](../R03Component/src/App.js)

---

### useEffect

> `useEffect(함수, [의존성 배열])`는 렌더링이 끝난 뒤 실행되는 Hook이다.

| 의존성 배열 | 실행 시점 |
| --- | --- |
| `[]` | 처음 한 번 |
| `[count]` | `count`가 바뀔 때 |
| 생략 | 렌더링마다 |

Hook은 `use`로 시작하며 컴포넌트 최상단에서 호출한다.

<br>

| 의존성 배열 | 실행 시점 |
| --- | --- |
| 생략 | 렌더링할 때마다 |
| `[]` | 처음 한 번 |
| `[a, b]` | a 또는 b가 바뀔 때 |

---

### 렌더링 흐름

> state나 props가 바뀌면 컴포넌트가 다시 실행되고, React는 바뀐 부분만 화면에 반영한다.

컴포넌트 안은 보통 state, 핸들러, JSX 반환 순서로 쓴다.

---

### 연습문제

> state와 이벤트로 카운터 같은 컴포넌트를 만든다.

<br>

- 예제 코드: [컴포넌트 연습문제](../R03ComponentEx/src/Ch03Component/C03Ex.jsx)
