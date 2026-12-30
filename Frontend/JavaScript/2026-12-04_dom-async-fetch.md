# 2026-12-04 TIL | JavaScript DOM·이벤트·예외 처리·비동기

## 01. 학습 개요

- **학습일:** 2026-12-04
- **분류:** Frontend/JavaScript
- **핵심 키워드:** DOM, event, try/catch, spread, Promise, async/await, fetch
- **한 줄 요약:** DOM 조작, 사용자 이벤트, 예외 처리와 비동기 fetch 요청을 실습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> JavaScript로 HTML 요소를 선택하고 화면을 바꾼 뒤, 클릭·입력·폼 제출에 반응하는 기능을 만들었다. 예외 처리와 Promise·async/await를 통해 오류와 비동기 작업의 흐름도 함께 학습했다.

- 학습일: 2026-12-04
- 핵심 주제: DOM, 이벤트, 예외 처리, 스프레드, 옵셔널 체이닝, 널 병합, 비동기 처리
- 학습 자료: `dom.html`, `dom.js`, `event.html`, `event.js`, `try.js`, `async.js`
- 실습 환경: HTML 연결 실습은 브라우저와 개발자 도구, DOM이 없는 콘솔 예제는 Node.js

### 오늘의 학습 목표

- CSS 선택자로 HTML 요소를 찾아 내용과 클래스를 바꾼다.
- 새로운 요소를 생성·추가하고 기존 요소를 삭제한다.
- `click`, `input`, `submit` 이벤트에 콜백을 등록한다.
- 폼 데이터를 객체로 바꾸고 화면에 결과를 표시한다.
- `try / catch / finally`와 `throw new Error()`의 역할을 구분한다.
- 스프레드, `?.`, `??`를 사용해 배열·객체와 선택적인 값을 다룬다.
- 타이머, Promise, `async / await`, `fetch()`의 실행 흐름을 설명한다.

### 1. 실습 파일 구성과 실행 환경

| 파일 | 역할 | 실행 방법 |
| --- | --- | --- |
| `dom.html`  • `dom.js` | 요소 선택, 텍스트·클래스 변경, 요소 추가·삭제 | 같은 폴더에 두고 HTML을 브라우저에서 열기 |
| `event.html`  • `event.js` | 좋아요, 글자 수, 가입 폼 | 같은 폴더에 두고 HTML을 브라우저에서 열기 |
| `try.js` | JSON 오류 처리, 직접 오류 발생, 배열·객체 문법 | `node try.js` |
| `async.js` | 비동기 실행과 사용자 정보 요청 | `fetch`를 지원하는 Node.js에서 `node async.js` 또는 브라우저 스크립트로 실행 |

`document`는 브라우저가 제공하는 DOM 객체다. 따라서 `node dom.js`나 `node event.js`로 실행하면 일반 Node.js 환경에서는 `document is not defined` 오류가 난다. 두 파일은 연결된 HTML을 열어 확인한다. 이 오류는 실행 환경을 구분하기 위한 설명이며, 실제로 겪은 오류라고 기록한 것은 아니다.

#### 1-1. defer로 HTML이 준비된 뒤 스크립트 실행하기

```html
<script src="dom.js" defer></script>
```

오늘 HTML은 `<head>`에서 외부 스크립트를 연결하면서 `defer`를 사용했다. 브라우저는 HTML을 읽는 동안 스크립트를 가져오고, HTML 파싱이 끝난 뒤 실행한다. 아래쪽 `<body>`에 있는 요소를 스크립트에서 선택할 수 있게 하는 설정이다. `event.html`도 같은 방식으로 `event.js`를 연결한다.

### 2. DOM: JavaScript로 화면의 요소 다루기

DOM은 HTML 문서를 객체와 트리 구조로 다룰 수 있게 하는 인터페이스다. 오늘 실습에서는 요소를 선택한 뒤 내용을 읽거나 바꾸고, 클래스를 적용하고, 목록을 추가·삭제했다.

#### 2-1. 기본 HTML 준비

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>DOM 실습</title>
    <script src="dom.js" defer></script>
    <style>
      .active {
        color: blueviolet;
        font-weight: 700;
      }
    </style>
  </head>
  <body>
    <h1 id="title">DOM 연습</h1>
    <ul class="menu">
      <li class="item">홈</li>
      <li class="item">소개</li>
      <li class="item">연락처</li>
    </ul>
    <div id="box"></div>
  </body>
</html>
```

`#title`은 제목, `.menu`는 메뉴 목록, `.item`은 각 메뉴 항목, `#box`는 HTML 내용을 넣을 영역이다. `.active` 클래스가 붙으면 글자가 보라색 계열의 굵은 글씨로 표시된다.

#### 2-2. 요소 선택과 내용 읽기

```javascript
const title = document.querySelector("#title"); // id : #
const items = document.querySelectorAll(".item"); // class : .

console.log(title.textContent);
console.log(items.length);

items.forEach((item) => console.log(item.textContent));
```

| 코드 | 의미 |
| --- | --- |
| `querySelector("#title")` | 조건에 맞는 첫 요소 하나 선택 |
| `querySelectorAll(".item")` | 조건에 맞는 요소들을 정적인 NodeList로 선택 |
| `title.textContent` | 제목의 텍스트 읽기 |
| `items.length` | 선택한 요소 수 확인 |
| `items.forEach(...)` | 선택한 요소를 하나씩 꺼내 처리 |

화면을 바꾸기 전에 실행되는 로그의 예상 순서:

```txt
DOM 연습
3
홈
소개
연락처
```

`#`는 id, `.`은 class 선택자다. `querySelector()`는 일치하는 요소가 없으면 `null`을 반환한다. 선택 결과가 예상과 다르면 HTML의 id·class 이름과 스크립트 실행 시점을 먼저 확인한다.

#### 2-3. 텍스트와 클래스 변경

```javascript
title.textContent = "제목 변경";
items[0].classList.add("active");
items[1].classList.toggle("active");

console.log(items[1].classList.contains("active"));
```

| 작업 | 결과 |
| --- | --- |
| `title.textContent = "제목 변경"` | 화면의 제목 변경 |
| `items[0].classList.add("active")` | 홈에 active 추가 |
| `items[1].classList.toggle("active")` | 소개에 active가 없으므로 추가 |
| `items[1].classList.contains("active")` | 클래스가 있으므로 `true` 출력 |

`toggle()`은 클래스가 있으면 제거하고 없으면 추가한다. 이 예제의 `items[1]`은 처음에 active가 없어서 실행 후 `true`가 된다.

#### 2-4. textContent와 innerHTML 구분

```javascript
const box = document.querySelector("#box");
// box.textContent = "<b>굵게<b>"
box.innerHTML = "<b><u>굵게</u></b>";
```

| 속성 | 태그가 포함된 문자열을 넣으면 |
| --- | --- |
| `textContent` | 태그 기호까지 글자로 표시 |
| `innerHTML` | 문자열을 HTML로 해석하여 요소 생성 |

원문의 실행 코드에서는 `굵게`에 굵은 글씨와 밑줄이 적용된다. 비교용 주석의 HTML은 닫는 태그를 `</b>`로 적어야 한다. 사용자 입력처럼 신뢰할 수 없는 문자열을 표시할 때는 `textContent`를 우선 사용한다.

#### 2-5. 요소 생성·추가·삭제

```javascript
// DOM Element 추가
const menu = document.querySelector(".menu");
const li = document.createElement("li");
li.className = "item";
li.textContent = "블로그";
menu.append(li); // 맨 뒤에 추가
items[2].remove(); // 삭제
```

1. `.menu`를 선택한다.
2. `createElement("li")`로 새 목록 요소를 만든다.
3. `className`과 `textContent`를 설정한다.
4. `append()`로 메뉴 맨 뒤에 붙인다.
5. 기존의 세 번째 항목인 연락처를 `remove()`로 삭제한다.

코드 기준 최종 화면의 메뉴는 **홈 → 소개 → 블로그**다. 홈과 소개에는 active가 적용되어 있다.

보충 설명: `querySelectorAll()`의 결과는 선택 당시의 요소 목록이다. 나중에 블로그를 추가해도 기존 `items`에 자동으로 포함되지 않는다. 연락처를 화면에서 삭제해도 기존 `items[2]`는 그 요소를 계속 참조한다. 이 예제에서는 기존 `items.length`와 새로 선택한 `.item` 개수가 모두 3이지만, 구성원은 다르다. [MDN — querySelectorAll](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll)

### 3. 이벤트: 사용자의 동작에 반응하기

이벤트는 클릭·입력·제출처럼 브라우저에서 발생하는 동작이다. `addEventListener("이벤트명", 콜백)`으로 해당 동작이 발생했을 때 실행할 함수를 등록한다. 어제 배운 콜백을 실제 화면 기능에 연결한 부분이다.

#### 3-1. 이벤트 실습 HTML

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>이벤트 실습</title>
    <script src="event.js" defer></script>
  </head>
  <body>
    <button id="like" type="button">좋아요</button> <span id="count">0</span>
    <p>
      <textarea id="memo" maxlength="50" rows="3"></textarea
      ><span id="len">0/50</span>
    </p>

    <form id="signup">
      <input name="nickname" required placeholder="닉네임" />
      <button type="submit">가입</button>
    </form>
    <p id="msg"></p>
  </body>
</html>
```

| 요소 | 역할 |
| --- | --- |
| `#like`, `#count` | 좋아요 버튼과 횟수 표시 |
| `#memo`, `#len` | 최대 50 입력 단위의 메모와 길이 표시 |
| `#signup` | 가입 폼 |
| `name="nickname"` | 폼 데이터를 만들 때 사용할 키 |
| `required` | 비어 있는 입력의 일반적인 폼 제출 방지 |
| `#msg` | 가입 안내 문구 표시 |

#### 3-2. click: 좋아요 횟수 올리기

```javascript
const like = document.querySelector("#like");
const count = document.querySelector("#count");

// 좋아요 횟수
let likes = 0;

// 버튼 클릭 이벤트 선언
like.addEventListener("click", (event) => {
  likes += 1; // likes++;
  // 출력
  count.textContent = likes;
  console.log(event.type, event.target.id);
});
```

`likes`는 클릭 사이에도 유지되는 상태 값이다. 버튼을 누를 때마다 1을 더하고, `count.textContent`에 넣어 화면을 갱신한다. 세 번 클릭하면 화면에는 `3`이 표시되고, 각 클릭의 콘솔에는 이 HTML 기준 `click like`가 출력된다.

| 이벤트 객체의 값 | 의미 |
| --- | --- |
| `event.type` | 발생한 이벤트의 종류 |
| `event.target` | 이벤트가 발생한 대상 |
| `event.target.id` | 그 대상 요소의 id |

`event`와 다음 예제의 `e`는 매개변수 이름이다. 이름이 달라도 전달받는 이벤트 객체를 사용하는 역할은 같다.

#### 3-3. input: 입력한 내용의 길이 표시

```javascript
// 텍스트 변경 이벤트 선언
const memo = document.querySelector("#memo");
const len = document.querySelector("#len");

memo.addEventListener("input", (e) => {
  len.textContent = `${e.target.value.length}/50`;
});
```

메모 내용이 바뀔 때 `input` 이벤트가 발생한다. `e.target.value`로 현재 입력값을 읽고 `.length`를 계산한다. 예를 들어 `안녕하세요`를 입력하면 `5/50`, 내용을 모두 지우면 `0/50`으로 바뀐다.

HTML의 `maxlength="50"`은 입력 길이를 제한하고, JavaScript는 현재 길이를 화면에 보여준다. `.length`와 HTML의 maxlength는 UTF-16 코드 단위 기준이므로 이모지는 화면에 보이는 한 글자와 수치가 다를 수 있다. 오늘 실습의 일반적인 한글·영문 입력부터 확인한다.

#### 3-4. submit: 페이지 이동 없이 입력값 처리

```javascript
const signup = document.querySelector("#signup");
const msg = document.querySelector("#msg");

signup.addEventListener("submit", (event) => {
  event.preventDefault(); // 새로고침 막기
  // FormData의 [키, 값] 항목들로 객체 생성
  const data = Object.fromEntries(new FormData(signup));
  msg.textContent = `${data.nickname}님 환영합니다!`;

  // 폼 태그 초기화
  signup.reset();
});
```

1. 제출 시 `submit` 이벤트가 발생한다.
2. `preventDefault()`로 폼의 기본 제출 동작을 막는다.
3. `new FormData(signup)`으로 폼의 데이터를 모은다.
4. `Object.fromEntries(...)`로 키와 값이 있는 객체를 만든다.
5. `data.nickname`으로 입력값을 읽어 환영 문구를 표시한다.
6. `signup.reset()`으로 입력칸을 초기화한다.

닉네임에 `김칸트`를 입력하고 제출하면 화면에 \*\*김칸트님 환영합니다!\*\*가 표시된다. input이 비어 있으면 `required`에 따른 브라우저의 기본 유효성 검사가 일반적인 제출을 막는다. 폼 데이터의 키는 `id`가 아닌 `name="nickname"`에서 나온다.

여기서 `preventDefault()`는 주석의 '새로고침 막기'보다 정확하게는 **기본 폼 제출을 막는 것**이다. 실제 회원 정보 저장이나 서버 가입 요청은 이 코드에 포함되어 있지 않다.

### 4. 예외 처리: 실패했을 때 실행할 코드 정하기

#### 4-1. try / catch / finally

| 구문 | 역할 |
| --- | --- |
| `try` | 오류가 발생할 수 있는 코드 실행 |
| `catch (error)` | try에서 발생한 예외 처리 |
| `finally` | try·catch를 떠나기 전에 공통 마무리 실행 |

```javascript
function parseUser(text) {
  try {
    return JSON.parse(text); // JSON 문자열을 JavaScript 값으로 변환
  } catch (error) {
    console.log("읽기 실패", error.name);
    return null;
  } finally {
    console.log("JSON 파싱 작업 종료");
  }
}

console.log(parseUser('{"name": "김칸트"}'));
console.log(parseUser('{name: "홍길동"}'));
```

첫 문자열은 키가 큰따옴표로 감싸진 유효한 JSON이다. 두 번째 문자열은 `name`에 큰따옴표가 없어 JSON 문법 오류가 난다. `JSON.parse()`는 JSON 문자열을 JavaScript 값으로 변환하며, 이 예제의 결과는 객체다.

`console.clear()`의 영향을 제외하고 이 부분만 실행한 결과:

```txt
JSON 파싱 작업 종료
{ name: '김칸트' }
읽기 실패 SyntaxError
JSON 파싱 작업 종료
null
```

성공하면 객체, 실패하면 `null`을 반환한다. `try`나 `catch`에 `return`이 있어도 이 예제에서는 `finally`의 로그가 먼저 실행되고, 이후 함수가 반환되어 바깥 `console.log()`가 값을 출력한다. 객체의 따옴표 등 출력 모양은 콘솔에 따라 다를 수 있다. [MDN — try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)

#### 4-2. throw new Error(): 조건에 따라 직접 오류 발생시키기

```javascript
function withdraw(balance, amount) {
  // 잔액보다 출금요청 금액이 큰 경우
  if (amount > balance)
    throw new Error(`잔액이 부족합니다. (잔액: ${balance})`);
}

try {
  withdraw(10000, 20000);
} catch (error) {
  console.log("실패:", error.message);
}
```

```txt
실패: 잔액이 부족합니다. (잔액: 10000)
```

잔액 10,000보다 출금 요청 20,000이 커서 직접 오류를 발생시킨다. `catch`에서는 `error.message`로 작성한 메시지를 읽는다. 앞의 `error.name`은 오류의 종류, `error.message`는 상세 설명이라는 차이가 있다.

이 함수는 잔액 부족 조건을 검사하는 수업 예제다. 성공 시 잔액 차감이나 결과 반환은 구현되어 있지 않으므로, 실제 출금 처리가 끝났다고 해석하면 안 된다.

### 5. 배열·객체 문법 확장

#### 5-1. 스프레드: 기존 값을 펼쳐 새 배열·객체 만들기

```javascript
const total = [...nums, 4, 5]; // [1, 2, 3, 4, 5]

console.log(total);

// 객체 스프레드
const settings = { theme: "dark", fontsize: 16 };

const globalSettings = { ...settings, fontFamily: "namu gothic" };
console.log(globalSettings);
```

```txt
[1, 2, 3, 4, 5]
{ theme: 'dark', fontsize: 16, fontFamily: 'namu gothic' }
```

`...nums`는 배열의 요소를, `...settings`는 객체의 속성을 새 배열·객체에 펼쳐 넣는다. 원본에는 4·5나 fontFamily가 추가되지 않는다. 스프레드는 얕은 복사이므로 중첩된 배열·객체까지 모두 독립적으로 복사하는 것은 아니다.

#### 5-2. 옵셔널 체이닝 ?.: 없는 속성·메서드에 접근하기

```javascript
const user = { name: "김칸트", age: 23, level: 10 };

console.log(user.profile?.image); // 에러 대신에 undefined
// console.log(user.getLevel());
console.log(user.getLevel?.()); // 없는 메서드도 안전하게
```

```txt
undefined
undefined
```

`user.profile`이 없으므로 `.image` 접근을 이어가지 않고 `undefined`가 된다. `getLevel` 메서드도 없으므로 `user.getLevel?.()`은 호출을 건너뛴다. `?.`가 검사하는 값이 `null` 또는 `undefined`일 때 적용되는 동작이다.

`?.`는 모든 오류를 막는 연산자가 아니다. 선언하지 않은 변수에 쓰거나, 존재하지만 함수가 아닌 값을 호출하면 오류가 날 수 있다. 오늘 예제처럼 누락될 수 있는 속성·메서드에 사용한다. [MDN — Optional chaining](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining)

#### 5-3. 널 병합 ??: 값이 없을 때 기본값 사용

```javascript
console.log(user.level ?? 50); // 10
console.log(user.nickname ?? "익명사용자"); // 익명사용자
```

왼쪽 값이 `null` 또는 `undefined`일 때만 오른쪽 기본값을 사용한다. 원문의 주석은 null만 언급했지만 undefined도 포함된다.

보완 비교 예제 — 오늘 배운 문법으로 기본값 조건 확인:

```javascript
console.log(0 ?? 50); // 0
console.log(null ?? 50); // 50
console.log(undefined ?? "익명사용자"); // 익명사용자
```

| 문법 | 해결하려는 상황 |
| --- | --- |
| `user.profile?.image` | 중간 값이 없어 속성 접근이 실패할 수 있음 |
| `user.nickname ?? "익명사용자"` | 값이 null·undefined일 때 기본값이 필요함 |
| `...settings` | 기존 속성을 새 객체에 펼쳐 넣어야 함 |

### 6. 비동기 처리: 완료 시점을 기다려 결과 사용하기

`async.js` 앞부분의 타이머·Promise 코드는 원문에서 주석 처리되어 있다. 아래는 해당 부분의 주석을 해제해 설명한 예제다. 현재 파일에서 실제로 호출되는 함수는 마지막의 `main()`이다.

#### 6-1. setTimeout과 실행 순서

```javascript
console.log("1. 시작");
setTimeout(() => console.log("3. 타이머 (1000ms)"), 1000);
console.log("2. 종료");
```

```txt
1. 시작
2. 종료
3. 타이머 (1000ms)
```

타이머를 등록한 뒤 다음 줄이 먼저 실행된다. 타이머 콜백은 약 1초 뒤 실행 가능한 시점에 실행되며, 정확히 1,000ms에 실행된다는 보장은 없다. 브라우저는 Web API, Node.js는 자체 실행 환경을 통해 타이머를 제공한다.

#### 6-2. Promise의 세 가지 상태

| 상태 | 뜻 | 오늘 코드의 연결점 |
| --- | --- | --- |
| `pending` | 아직 처리 중 | 타이머 완료 전 |
| `fulfilled` | 성공 값으로 완료 | `resolve("작업완료")` |
| `rejected` | 실패 이유로 완료 | `reject("작업실패")` |

Promise는 작업의 향후 성공 값이나 실패 이유를 다루는 객체다. `new Promise()`에 전달한 함수 자체는 즉시 실행된다. 오늘 예제에서 지연되는 부분은 `setTimeout()`의 콜백이다.

```javascript
const success = new Promise((resolve, reject) => {
  // 성공 흐름을 확인하려면 다음 줄을 사용한다.
  // setTimeout(() => resolve("작업완료"), 1000);

  // 원문에서 선택한 실패 흐름
  setTimeout(() => reject("작업실패"), 1000);
});

console.log("Promise 생성 :", success);

success
  .then((result) => {
    console.log("작업완료 후 처리: ", result);
    console.log("Promise의 상태: ", success);
  })
  .catch((error) => {
    console.log("작업실패 후 처리: ", error);
    console.log("Promise 상태: ", success);
  })
  .finally(() => console.log("비동기 처리 완료"));
```

실패 흐름에서는 생성 직후 pending을 관찰하고, 이후 `작업실패 후 처리: 작업실패`, rejected 상태, `비동기 처리 완료` 순으로 확인한다. 성공 흐름으로 바꾸면 `.then()`이 값을 받는다. 성공·실패 타이머 중 하나만 사용해 비교한다. Promise 객체의 표시 형식은 실행 환경에 따라 달라진다.

| 메서드 | 역할 |
| --- | --- |
| `.then()` | 성공 결과를 받는 콜백 등록 |
| `.catch()` | 거부된 Promise의 실패 처리 콜백 등록 |
| `.finally()` | 앞선 처리 흐름이 끝난 뒤 공통 마무리 콜백 등록 |

#### 6-3. async 함수의 반환값

```javascript
async function getScore() {
  return 100;
}
```

함수 안에서 100을 반환해도 `async` 함수 호출의 반환값은 Promise다. `getScore()`를 선언하는 것과 호출하는 것은 다르다. 원문 맨 아래의 호출 코드는 주석 처리되어 있다.

보완 예제 — 반환된 값을 읽는 방법:

```javascript
getScore().then((score) => {
  console.log(score); // 100
});
```

#### 6-4. await fetch(): 서버에서 사용자 정보 가져오기

```javascript
async function main() {
  // Promise가 완료될 때까지 이함수의 실행을 기다린다.
  const response = await fetch("https://jsonplaceholder.typicode.com/users/1");
  // HTTP 상태 코드 출력
  console.log(response.status);
  const user = await response.json();
  console.log(user.name);
}

// 비동기 호출
main();
```

1. `main()`을 호출한다.
2. `fetch()`로 사용자 한 명의 정보를 요청한다.
3. 첫 `await`는 응답을 받을 때까지 main 내부의 다음 실행을 미룬다.
4. `response.status`로 HTTP 상태 코드를 출력한다.
5. 두 번째 `await`는 응답 본문을 JSON으로 읽는 작업이 끝나기를 기다린다.
6. 변환한 값에서 `user.name`을 읽는다.

`await`는 이 함수의 이후 실행을 기다리게 하며, 프로그램 전체를 멈추게 하는 것은 아니다. 함수 바깥의 다른 작업은 계속 진행할 수 있다.

요청이 정상적으로 성공하면 HTTP 성공 상태 코드와 응답에 들어 있는 사용자 이름을 출력한다. 외부 API의 현재 응답값은 이번 정리 과정에서 실제 요청으로 검증하지 않았으므로 특정 이름을 확정된 실행 결과로 적지 않았다.

#### 6-5. 오늘 예제의 오류 처리 범위

원문의 `main()`에는 `try / catch`가 없다. 네트워크 요청이나 JSON 읽기가 실패했을 때의 처리는 추가 연습으로 연결할 수 있다. 또 `fetch()`는 HTTP 404·500 응답만으로 자동 reject되지 않는다. 상태 코드를 보고 성공 여부를 따로 판단해야 한다. [MDN — Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)

보완 예제 — 오늘 배운 예외 처리를 기존 main에 결합하기:

```javascript
async function main() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");
    console.log(response.status);

    if (response.status !== 200) {
      throw new Error(`요청 실패: ${response.status}`);
    }

    const user = await response.json();
    console.log(user.name);
  } catch (error) {
    console.log("사용자 정보 조회 실패:", error.message);
  }
}

main();
```

이 보완 코드는 원문 main을 **대체해서** 독립 실행한다. 오늘의 사용자 조회 예제에서는 200을 성공으로 확인했지만, API에 따라 성공 상태가 다른 2xx일 수도 있다. 추가 문법을 도입하기보다 수업에서 사용한 조건문·throw·try/catch를 연결했다.

### 7. 원문 주석과 헷갈리기 쉬운 부분 정리

| 원문 또는 확인할 부분 | 정확한 이해 |
| --- | --- |
| `querySelectorAll()` 결과를 배열처럼 사용 | 배열과 비슷하게 순회하지만 정적인 NodeList이며 자동 갱신되지 않음 |
| DOM 코드의 `class : .s` | class 선택자의 접두사는 `.`이며 실제 선택은 `.item` |
| `DDM Element 추가` | `DOM Element 추가`의 주석 오타 |
| 비교 주석의 `**굵게<b>` | 닫는 태그는 `**` |
| `Object.fromEntiries` | 올바른 이름은 `Object.fromEntries`; 실행 코드는 이미 올바름 |
| `JSON.parse()`는 JSON 객체를 반환 | JSON 문자열을 JavaScript 값으로 변환; 예제에서는 객체 |
| `return`을 만나면 finally가 생략되는가? | 이 예제에서는 finally 실행 후 반환 |
| `??`는 null만 확인하는가? | null과 undefined를 확인 |
| Promise라면 내부 코드가 전부 나중에 실행되는가? | 생성자에 전달한 함수는 즉시 실행; 타이머 콜백 등은 별도 |
| `await`는 프로그램 전체를 정지시키는가? | 현재 async 함수의 이후 실행을 기다리게 함 |
| fetch는 HTTP 오류 응답이면 항상 catch로 가는가? | HTTP 상태만으로 자동 reject되지 않으므로 별도 확인 필요 |

원문의 주요 실행 로직은 유지하고 주석의 오타·부정확한 설명을 바로잡았다. 예외 처리 결합과 비교용 코드는 **보완 예제**로 구분했다. 실제로 겪었다는 설명이 없는 오류를 개인의 오류 경험으로 꾸미지 않았다.

### 8. 복습 실행 순서와 확인할 결과

| 순서 | 확인할 내용 | 기대 결과 |
| --- | --- | --- |
| 1 | dom.html 열기 | 제목 변경, 홈·소개에 active, 연락처 대신 블로그 |
| 2 | event.html에서 좋아요 3회 클릭 | 횟수 3 |
| 3 | 메모에 안녕하세요 입력 후 삭제 | 5/50 → 0/50 |
| 4 | 김칸트 입력 후 폼 제출 | 환영 문구 표시, 입력칸 초기화, 페이지 이동 없음 |
| 5 | parseUser 예제 실행 | 성공 객체·실패 null, 두 경우 모두 finally 로그 |
| 6 | 잔액 부족 예제 실행 | 실패 메시지를 catch에서 출력 |
| 7 | 타이머 예제 주석 해제 | 시작 → 종료 → 타이머 |
| 8 | Promise 성공·실패를 각각 실행 | then 또는 catch 이후 finally |
| 9 | main 실행 | 네트워크 성공 시 상태 코드와 사용자 이름 |

원문 `try.js`의 `console.clear()`는 이전 콘솔 출력을 지울 수 있다. 결과를 한 번에 비교하려면 복습할 때 잠시 주석 처리하거나 단원별로 실행한다. 비동기 예제의 주석을 한꺼번에 해제하면 로그가 섞일 수 있으므로 한 예제씩 확인한다.

정리 과정의 검증: Node.js에서 `try.js`를 실행해 JSON 성공·실패, finally 순서, 잔액 부족 메시지, 스프레드와 `?.`·`??` 결과를 확인했다. 비동기 부분은 별도 확인 코드로 타이머의 실행 순서, Promise 성공·실패 후 finally, async 반환값을 점검했다. 타이머 검증에서는 대기 시간을 줄였다. 브라우저 화면·실제 사용자 입력·외부 API 통신은 이번 검증에 포함하지 않았으며, 위의 화면 결과는 제공 코드에 따른 예상 동작이다.

### 9. 복습 체크리스트

- [ ] DOM 코드를 Node.js에서 바로 실행할 수 없는 이유 설명하기
- [ ] `defer`와 요소 선택 시점의 관계 설명하기
- [ ] `querySelector()`와 `querySelectorAll()`의 반환값 구분하기
- [ ] `textContent`와 `innerHTML`로 같은 문자열을 표시해 비교하기
- [ ] `add()`, `toggle()`, `contains()`의 차이 설명하기
- [ ] createElement → 속성 설정 → append 순서로 메뉴 추가하기
- [ ] 좋아요 버튼의 상태 값과 화면 갱신 코드 구분하기
- [ ] input 이벤트에서 현재 입력값 읽기
- [ ] 폼의 `name`과 FormData 객체의 키 연결하기
- [ ] try·catch의 return과 finally 실행 순서 예상하기
- [ ] [error.name](http://error.name)과 error.message의 차이 설명하기
- [ ] `?.`와 `??`의 역할을 예제로 구분하기
- [ ] 원본 배열·객체를 유지하면서 스프레드로 새 값 만들기
- [ ] Promise의 세 상태와 then·catch·finally 설명하기
- [ ] async 함수의 반환값을 then 또는 await로 읽기
- [ ] fetch 예제에 오늘 배운 예외 처리를 연결하기

### 10. 오늘의 학습 정리와 다음 연습

어제 배운 함수·콜백·배열·객체가 오늘은 실제 화면을 다루는 코드로 이어졌다. 이벤트 리스너에 콜백을 전달하고, 이벤트가 발생했을 때 입력값을 읽어 DOM을 바꾸는 흐름이 핵심이었다.

예외 처리에서는 정상 흐름과 실패 흐름을 나누고, finally가 어느 시점에 실행되는지 순서대로 확인하는 것이 중요하다. 비동기 처리에서는 함수 호출 즉시 얻는 Promise와 나중에 얻는 실제 결과를 구분해야 한다.

다음 연습에서는 오늘 만든 좋아요·글자 수·폼 기능을 자료 없이 다시 작성해 본다. 이후 사용자 정보 요청에 예외 처리를 결합하고, 요청한 데이터를 화면에 표시하는 기능으로 연결해 본다. 이 항목은 앞으로의 연습 제안이며 이미 완료한 작업으로 표시하지 않았다.

### 학습 자료와 이전 기록

- 기준 자료: 오늘 전달한 HTML·JavaScript 파일 6개. 주석 처리된 코드도 수업 범위에 포함해 설명했다.
- 이전 학습: [12/3 TIL](2026-12-03_functions-arrays-json.md)
- 참고 문서는 해당 개념 설명 옆에 연결했다. 수업에 없던 확장 코드는 보완 예제로 구분했다.

## 03. 검증 및 트러블슈팅

브라우저에서 이벤트 대상과 선택자를 확인하고, API 실패는 네트워크 오류와 HTTP 상태 오류를 구분한다. 보완 예제는 수업 원본과 구분한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] click/input/submit에서 이벤트가 실행되는 시점과 preventDefault 역할을 설명한다.
- [ ] try/catch/finally의 실행 순서를 오류 예제로 확인한다.
- [ ] fetch 응답 상태와 JSON 변환을 각각 확인하고 로딩·오류 표시를 연습한다.
