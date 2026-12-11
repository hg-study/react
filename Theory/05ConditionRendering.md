# Condition Rendering

- [조건부 렌더링](#조건부-렌더링)
- [if 문](#if-문)
- [삼항 연산자](#삼항-연산자)
- [&& 연산자](#-연산자)
- [연습문제](#연습문제)

<br>

---

### 조건부 렌더링

> 조건부 렌더링은 값에 따라 다른 화면을 보여 주는 것이다.

JSX의 `{}` 안에는 `if`를 쓸 수 없어 삼항 연산자나 `&&`를 쓴다.

---

### if 문

> 컴포넌트 안에서 `if`로 나눠 각각 `return`한다.

<br>

- 예제 코드: [if 문](../R05ConditionRendering/src/Ch05ConditionRendering/Component01.jsx)

---

### 삼항 연산자

> `조건 ? 참 : 거짓`은 JSX 안에서도 쓴다. 뒤에 세미콜론을 붙이면 화면에 `;`가 보인다.

<br>

```jsx
return isAuth ? <h1>인증 완료 상태</h1> : <h1>로그인이 필요합니다.</h1>
```

<br>

- 예제 코드: [삼항 연산자](../R05ConditionRendering/src/Ch05ConditionRendering/Component02.jsx)

---

### && 연산자

> `조건 && JSX`는 참일 때만 출력한다.

값이 없을 수 있으면 `items && items.map(...)`으로 확인한다.

<br>

- 예제 코드: [&& 연산자](../R05ConditionRendering/src/Ch05ConditionRendering/Component03.jsx), [App.js](../R05ConditionRendering/src/App.js)

---

### 연습문제

> 로그인 여부, 권한, 목록 유무에 따라 다른 화면을 만든다.

<br>

- 예제 코드: [조건부 렌더링 연습문제](../R05ConditionRenderingEx/src/Ch05ConditionRenderingEx/C05Ex.jsx)
