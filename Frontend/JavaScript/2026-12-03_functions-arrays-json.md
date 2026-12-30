# 2026-12-03 TIL | JavaScript 함수·콜백·객체·JSON

## 01. 학습 개요

- **학습일:** 2026-12-03
- **분류:** Frontend/JavaScript
- **핵심 키워드:** hoisting, TDZ, 함수, callback, 배열, 객체, JSON
- **한 줄 요약:** 선언 위치에 따른 동작, 함수와 콜백, 배열·객체·JSON으로 상품 재고 계산을 실습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> 함수를 선언하고 값을 주고받는 방법부터, 콜백·배열·객체·JSON을 활용한 데이터 처리까지 실습했다.

- 학습일: 2026-12-03
- 학습 자료: 오늘 수업에서 작성한 JavaScript 코드
- 실행 환경: VS Code, Node.js
- 핵심 주제: 호이스팅, 스코프, 함수 선언과 표현식, 화살표 함수, 기본 매개변수, 널 병합 연산자, 콜백, 배열, 객체, JSON

### 오늘의 학습 목표

- 선언 방식에 따라 선언 전 접근이 어떻게 달라지는지 설명한다.
- 함수의 매개변수·인자·반환값을 구분한다.
- 함수를 다른 함수에 전달해 콜백으로 실행한다.
- 배열에 값을 추가하고 검색하거나 일부를 복사한다.
- 객체의 속성을 조회·추가·수정·삭제한다.
- 객체와 JSON 문자열을 변환하고 상품 재고 금액을 계산한다.

### 먼저 바로잡은 주석과 실행 흐름

원문 코드를 기준으로 설명하되, 실제 동작과 다른 주석은 아래처럼 바로잡았다. 추가로 만든 오류 재현·비교 예제에는 보완 예제라고 표시했다.

| 원문 또는 주석 | 정확한 동작 |
| --- | --- |
| `let bb = 20; console.log(bb); // ReferenceError` | 초기화 이후이므로 `20`이 정상 출력된다. 선언·초기화 전에 접근할 때 TDZ 오류가 발생한다. |
| `Arrow Function: Hoisting 불가` | `const` 변수에 대입하는 형태에서는 초기화 전 호출이 불가능하다. 함수 선언문과 달리 선언 전 호출할 수 없다는 뜻으로 이해한다. |
| `??`는 왼쪽이 `null`이면 오른쪽 반환 | `null`과 `undefined`일 때 오른쪽 값을 사용한다. |
| JSON 예제 다음의 파일 최상위 `return;` | CommonJS에서는 이후 모듈 실행을 끝낸다. 브라우저 일반 스크립트·ES 모듈에서는 문법 오류다. |

문서의 예제는 각각 독립 실행한다. 같은 이름의 `let`·`const`를 사용한 블록을 한 파일에 전부 이어 붙이면 중복 선언 오류가 생길 수 있다. 원문의 `console.clear()`는 이전 콘솔 내용을 지울 수 있으므로, 아래 결과는 단원별로 구분해 표시했다.

### 1. 호이스팅: 선언 전 접근은 모두 같지 않다

호이스팅은 실행 전에 선언에 관한 처리가 이루어지는 동작을 설명하는 말이다. 실제 소스 코드 줄이 이동하는 것은 아니다. 특히 `let`·`const`의 호이스팅 여부를 설명하는 표현은 자료마다 다를 수 있으므로, **초기화 전 접근 가능 여부**를 기준으로 기억한다.

#### 1-1. var: 선언 전 조회하면 undefined

```javascript
console.log(a);
var a = "전역변수";
```

실행 결과

```txt
undefined
```

선언은 먼저 처리되고 `undefined`로 초기화되지만, 문자열을 대입하는 문장은 원래 순서에 실행된다. 따라서 첫 출력에서는 아직 `"전역변수"`가 들어 있지 않다.

문자열 `"전역변수"`는 예제의 값이다. `var`라고 언제나 전역 변수가 되는 것은 아니다. Node.js CommonJS 파일의 최상위 변수는 모듈 범위를 가지며, 함수 안의 `var`도 함수 범위를 가진다.

#### 1-2. let / const: 초기화 전에는 TDZ

수업 원문은 다음과 같이 정상 실행된다.

```javascript
let bb = 20;
console.log(bb);
```

실행 결과

```txt
20
```

선언 전 접근을 확인하는 **보완 예제**다. 이 블록은 오류 재현용으로 따로 실행한다.

```javascript
console.log(bb);
let bb = 20;
```

실행 결과

```txt
ReferenceError: Cannot access 'bb' before initialization
```

스코프에 진입한 뒤 선언·초기화가 실행되기 전까지의 구간을 TDZ(Temporal Dead Zone)라고 한다. `const`도 초기화 전에 접근하면 같은 종류의 오류가 발생한다.

개념 확인: [MDN — 호이스팅](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting), [MDN — let과 TDZ](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let#temporal_dead_zone_tdz)

#### 1-3. 함수 선언문: 선언 앞에서 호출 가능

```javascript
getData();

function getData() {
  console.log("Data...");
}
```

실행 결과

```txt
Data...
```

이 예제의 함수 선언문은 함수 자체가 실행 전에 준비되므로, 선언보다 위에 있는 호출도 동작한다.

#### 1-4. const에 대입한 화살표 함수: 초기화 이후 호출

```javascript
const login = () => {
  console.log("로그인 성공");
};

login();
```

실행 결과

```txt
로그인 성공
```

순서를 바꿔 보는 **보완 예제**다.

```javascript
login();

const login = () => {
  console.log("로그인 성공");
};
```

실행 결과

```txt
ReferenceError: Cannot access 'login' before initialization
```

화살표 함수이기 때문에 모든 형태에서 똑같은 오류가 나는 것으로 외우기보다, **어떤 변수 선언에 함수를 대입했는지**를 함께 확인한다. `var`에 함수 표현식을 대입하고 대입 전에 호출하면 값이 `undefined`이므로 보통 `TypeError`가 발생한다.

| 형태 | 선언·대입 전 사용 |
| --- | --- |
| `var a = 값` | 조회 시 `undefined` |
| `let a = 값` / `const a = 값` | 초기화 전 조회 시 `ReferenceError` |
| `function fn() {}` | 이 예제처럼 같은 스코프의 선언 앞 호출 가능 |
| `const fn = function () {}` | 초기화 전 호출 시 `ReferenceError` |
| `const fn = () => {}` | 초기화 전 호출 시 `ReferenceError` |

### 2. 함수와 스코프

함수는 실행할 코드를 묶어 이름으로 호출하고, 필요한 값을 받아 처리하도록 만든다.

```javascript
function 함수명(매개변수1, 매개변수2) {
  // 처리할 코드
  return 반환값;
}
```

위 코드는 형식을 설명하는 틀이다. 실제 실습 코드는 다음과 같다.

```javascript
function getWeatherData() {
  const b = "오늘 날씨";

  if (true) {
    const c = "if문 내에서 선언된 변수";
    console.log(b);
    console.log(c);
  }
}

getWeatherData();
```

실행 결과

```txt
오늘 날씨
if문 내에서 선언된 변수
```

`b`는 함수 안에서 선언했으므로 그 함수 내부의 `if` 블록에서도 접근할 수 있다. `c`는 `if` 블록에서 선언했으므로 해당 블록 안에서 접근한다.

| 변수 | 접근할 수 있는 범위 |
| --- | --- |
| `b` | `getWeatherData()` 내부와 그 안쪽 블록 |
| `c` | 선언한 `if` 블록 내부 |

블록 범위를 확인하는 **보완 예제**다.

```javascript
function checkScope() {
  if (true) {
    const c = "블록 내부";
  }

  console.log(c);
}

checkScope();
```

실행 결과

```txt
ReferenceError: c is not defined
```

중괄호 안에서 선언한 `let`·`const`는 해당 블록을 벗어나 직접 사용할 수 없다. 함수 안에 선언한 `b`도 함수 밖에서는 접근할 수 없다.

### 3. 매개변수·인자·return

```javascript
function add(a, b) {
  let sum = a + b;
  return sum;
}

let result = add(10, 20);
console.log(result);
console.log(add(5, 2));
```

실행 결과

```txt
30
7
```

| 구분 | 코드에서의 예 | 의미 |
| --- | --- | --- |
| 매개변수(Parameter) | 함수 정의의 `a`, `b` | 전달받은 값을 사용할 이름 |
| 인자(Argument) | 호출의 `10`, `20` | 실제로 전달한 값 |
| 반환값 | `return sum`의 결과 `30` | 호출한 위치로 돌려주는 값 |
| 결과를 저장한 변수 | `result` | 반환된 값을 보관 |

`return`은 값을 돌려주면서 현재 함수 실행을 끝낸다. 위 함수는 `return a + b;`로 줄여 쓸 수 있다. 반환문 없이 끝나는 함수의 반환값은 `undefined`다. `console.log()`로 출력하는 일과 `return`으로 값을 돌려주는 일은 구분해야 한다.

### 4. 함수 표현식과 화살표 함수

#### 함수 표현식

```javascript
const sub = function (a, b) {
  return a - b;
};

console.log("뺄셈 연산 : 함수표현식", sub(10, 5));
```

실행 결과

```txt
뺄셈 연산 : 함수표현식 5
```

함수를 값으로 만들어 변수에 대입한 형태다. 변수에 담긴 함수를 `sub(10, 5)`로 호출한다.

#### 화살표 함수

```javascript
const mul = (a, b) => a * b;
console.log("화살표 함수: ", mul(5, 5));
```

실행 결과

```txt
화살표 함수:  25
```

중괄호 없이 식 하나를 쓰면 그 식의 결과를 반환한다. 아래처럼 중괄호를 사용하면 반환할 값을 `return`으로 적어야 한다.

```javascript
const mul = (a, b) => {
  return a * b;
};
```

| 방식 | 형태 |
| --- | --- |
| 함수 선언문 | `function add(a, b) { return a + b; }` |
| 함수 표현식 | `const sub = function (a, b) { return a - b; };` |
| 화살표 함수 | `const mul = (a, b) => a * b;` |

세 형태는 이번 계산 예제에 사용할 수 있지만 JavaScript의 모든 동작이 동일한 것은 아니다. 오늘은 선언 형태와 호출·반환 방법을 중심으로 구분한다.

### 5. 기본 매개변수

```javascript
function loginWithId(userId = "방문자") {
  console.log(userId, " 로그인 성공했습니다.");
}

loginWithId("zack");
loginWithId();
```

실행 결과

```txt
zack  로그인 성공했습니다.
방문자  로그인 성공했습니다.
```

인자를 생략하거나 `undefined`를 전달하면 기본값 `"방문자"`를 사용한다. `null`이나 빈 문자열은 실제 전달한 값이므로 기본값으로 바뀌지 않는다.

출력에 공백이 두 칸 있는 이유는 문자열 앞의 공백과 `console.log()`가 인자 사이에 넣는 공백이 함께 있기 때문이다. 원문 실행 결과를 그대로 표시했다.

### 6. 조기 반환과 널 병합 연산자 ??

```javascript
function divide(a, b) {
  if (b === 0) return null;
  return a / b;
}

console.log(divide(10, 0) ?? "0으로 나눌수 없습니다.");
console.log(divide(10, 2) ?? "0으로 나눌수 없습니다.");
```

실행 결과

```txt
0으로 나눌수 없습니다.
5
```

첫 번째 호출은 수업 원문이며, 두 번째 호출은 정상 반환을 비교하기 위해 추가했다. 함수는 `b === 0`이면 `null`을 반환하고 즉시 끝난다. 따라서 그 호출에서는 뒤의 나눗셈을 실행하지 않는다.

`왼쪽 ?? 오른쪽`은 왼쪽이 `null` 또는 `undefined`일 때 오른쪽 값을 사용한다. 그 외에는 왼쪽 값을 유지한다.

값별 차이를 확인하는 **보완 예제**다.

```javascript
console.log(null ?? "기본값");
console.log(undefined ?? "기본값");
console.log(0 ?? 100);
console.log(false ?? true);
console.log(JSON.stringify("" ?? "기본값"));
```

실행 결과

```txt
기본값
기본값
0
false
""
```

숫자 0도 유효한 결과일 수 있다. `??`는 0을 기본값으로 바꾸지 않는다. 마지막 줄은 빈 문자열이 유지되는 것을 보이기 위해 `JSON.stringify()`로 감싸 `""`로 표시했다.

참고: [MDN — Nullish coalescing operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)

### 7. 콜백 함수: 함수를 인자로 전달하기

```javascript
function repeat(time, action) {
  for (let i = 0; i < time; i++) {
    action(i);
  }
}

repeat(5, (n) => console.log(`${n}번째 실행`));
```

실행 결과

```txt
0번째 실행
1번째 실행
2번째 실행
3번째 실행
4번째 실행
```

`repeat()`는 반복 횟수와 실행할 함수를 전달받는다. 반복할 때마다 `action(i)`로 콜백을 호출하며 현재 `i`를 인자로 넘긴다. 화살표 함수의 매개변수 `n`에는 0, 1, 2, 3, 4가 순서대로 들어간다.

콜백 함수는 다른 함수에 전달되어 호출되는 함수다. 이 예제에서는 반복문 안에서 즉시 실행되며, 콜백이라고 항상 비동기로 실행되는 것은 아니다.

#### 이름 있는 함수도 전달할 수 있다

원문에서 주석 처리한 두 호출을 실행해 보는 예제다. `repeat()` 정의도 함께 적었다.

```javascript
function repeat(time, action) {
  for (let i = 0; i < time; i++) {
    action(i);
  }
}

function actionFunc(n) {
  console.log(`${n}번째 실행`);
}

repeat(10, actionFunc);
actionFunc(10);
```

실행 결과

```txt
0번째 실행
1번째 실행
2번째 실행
3번째 실행
4번째 실행
5번째 실행
6번째 실행
7번째 실행
8번째 실행
9번째 실행
10번째 실행
```

`repeat(10, actionFunc)`는 함수를 전달해 0\~9를 출력한다. 뒤의 `actionFunc(10)`은 직접 한 번 호출하므로 마지막에 10을 출력한다.

| 작성 | 의미 |
| --- | --- |
| `actionFunc` | 함수 자체를 전달 |
| `actionFunc(10)` | 함수를 바로 실행하고 그 반환값을 얻음 |

콜백을 전달하려는 자리에 무작정 `actionFunc()`를 쓰면 함수가 먼저 실행된다. 특히 오늘 함수는 반환문이 없으므로 반환값은 `undefined`다.

#### 매개변수 n을 빠뜨렸을 때

아래는 `n is not defined`의 원인을 이해하기 위한 **오류 재현용 보완 예제**다. 오늘 전달한 원문의 `actionFunc(n)`에는 매개변수가 올바르게 선언되어 있다.

```javascript
function actionFunc() {
  console.log(`${n}번째 실행`);
}

actionFunc(10);
```

실행 결과

```txt
ReferenceError: n is not defined
```

인자로 10을 넘기는 것만으로 `n`이라는 지역 변수가 자동으로 생기지는 않는다. `function actionFunc(n)`처럼 매개변수 이름을 선언해야 함수 안에서 사용할 수 있다.

### 8. 배열: 추가·조회·검색

```javascript
const fruits = ["사과", "바나나"];
console.log(fruits);

fruits.push("포도");
console.log(fruits);

fruits.unshift("딸기");
console.log(fruits);

console.log(fruits.length, fruits[2], fruits.at(-1));
console.log(fruits.indexOf("사과"));
console.log(fruits.indexOf("망고"));
console.log(fruits.includes("망고"));
```

실행 결과

```txt
[ '사과', '바나나' ]
[ '사과', '바나나', '포도' ]
[ '딸기', '사과', '바나나', '포도' ]
4 바나나 포도
1
-1
false
```

| 코드 | 기능 | 현재 배열 기준 결과 |
| --- | --- | --- |
| `push("포도")` | 맨 뒤에 추가 | 사과, 바나나, 포도 |
| `unshift("딸기")` | 맨 앞에 추가 | 딸기, 사과, 바나나, 포도 |
| `length` | 원소 개수 | 4 |
| `fruits[2]` | 인덱스 2의 값 | 바나나 |
| `at(-1)` | 마지막 값 | 포도 |
| `indexOf("사과")` | 처음 일치하는 인덱스 | 1 |
| `indexOf("망고")` | 없으면 -1 | -1 |
| `includes("망고")` | 포함 여부 | false |

배열 인덱스는 0부터 시작한다. `push()`와 `unshift()`는 원본 배열을 변경한다. `const`는 `fruits`에 다른 배열을 재대입하는 것을 막지만, 이처럼 배열 내부를 변경하는 것은 허용한다.

### 9. slice로 일부를 새 배열로 복사하기

```javascript
const fruits = ["딸기", "사과", "바나나", "포도"];
const copyArray = fruits.slice(1, 3);

console.log(copyArray);
console.log(fruits);
```

실행 결과

```txt
[ '사과', '바나나' ]
[ '딸기', '사과', '바나나', '포도' ]
```

수업에서 앞 단계의 배열을 그대로 사용한 코드를 독립 실행할 수 있도록 현재 배열을 다시 적었다. `slice(시작, 끝)`은 시작 인덱스를 포함하고 끝 인덱스는 제외한다. `slice(1, 3)`에서는 인덱스 1과 2만 가져온다.

원본에서 값을 삭제하는 메서드가 아니며 새 배열을 반환한다. 이 복사는 얕은 복사이므로, 배열 안에 객체가 있으면 그 객체까지 별도로 복제되는 것은 아니다.

### 10. 객체: 속성 조회·추가·수정·삭제

객체는 관련 데이터를 속성 이름과 값으로 묶는다. 수업 코드의 `user`는 이름·나이·기술 목록을 가진다.

원문의 중간 `return;`을 제거하고 객체 조작 부분을 실행하는 형태다. 아래 `console.log(user.age)`는 수정 결과 확인을 위해 추가했다.

```javascript
const user = {
  name: "이재현",
  age: 30,
  skills: ["HTML", "Javascript", "DB"],
};

console.log(user.name, user.age, user.skills[0]);

user.email = "member@example.com";
user.age = 28;
delete user.email;

user.skills.push("TS");

console.log(user.skills);
console.log(user.age);
```

실행 결과

```txt
이재현 30 HTML
[ 'HTML', 'Javascript', 'DB', 'TS' ]
28
```

| 코드 | 의미 |
| --- | --- |
| `user.name` | 이름 속성 조회 |
| `user.skills[0]` | 객체 안의 배열에서 첫 번째 기술 조회 |
| `user.email = "..."` | 없는 속성 추가 |
| `user.age = 28` | 기존 속성 수정 |
| `delete user.email` | 속성 삭제 |
| `user.skills.push("TS")` | 배열 속성에 새 값 추가 |

이름과 이메일은 수업 예제 값이다. `const user`여도 객체의 속성을 수정할 수 있다. `user = 다른객체`처럼 변수 자체에 다른 값을 재대입하는 일과 구분한다.

### 11. JSON.stringify와 JSON.parse

```javascript
const user = {
  name: "이재현",
  age: 30,
  skills: ["HTML", "Javascript", "DB"],
};

const jsonStr = JSON.stringify(user);
console.log(jsonStr);

const backObj = JSON.parse(jsonStr);
console.log(backObj.name, backObj.age, backObj.skills[1]);
```

실행 결과

```txt
{"name":"이재현","age":30,"skills":["HTML","Javascript","DB"]}
이재현 30 Javascript
```

원문에서는 JSON 변환을 객체 수정 전에 실행하므로 이 단계의 나이는 30이다. 위 예제도 같은 초기 상태에서 실행했다.

| 메서드 | 변환 방향 | 결과 자료형 |
| --- | --- | --- |
| `JSON.stringify(user)` | 객체 → JSON 문자열 | string |
| `JSON.parse(jsonStr)` | JSON 문자열 → JavaScript 값 | 이번 예제에서는 object |

메서드 이름은 `stringify`다. JSON은 데이터를 표현하는 텍스트 형식이며 JavaScript 객체 자체와는 다르다. 이번처럼 이름·숫자·문자열 배열로 이루어진 데이터를 문자열로 바꾸고 다시 읽는 데 사용할 수 있다. `parse()`에는 유효한 JSON 문자열을 전달해야 한다.

### 12. 원문의 return 때문에 뒤 코드가 실행되지 않는 이유

원문에서는 JSON 출력 다음에 다음 코드가 있다.

```javascript
return;

console.log(user.name, user.age, user.skills[0]);
```

이 줄의 의미는 실행 환경에 따라 구분해야 한다.

| 실행 환경 | 파일 최상위 `return;` 동작 |
| --- | --- |
| Node.js CommonJS 파일(`.cjs` 등) | 모듈이 함수로 감싸 실행되므로 가능하다. 여기서 모듈 실행이 끝나 뒤쪽 코드는 실행되지 않는다. |
| 브라우저 일반 스크립트 | 함수 밖의 `return`은 문법 오류다. 해당 스크립트가 실행되기 전에 파싱이 실패한다. |
| ES 모듈(`.mjs`, `type="module"` 등) | 함수 밖의 `return`은 문법 오류다. |

Node.js라도 프로젝트의 모듈 설정에 따라 `.js`를 처리하는 방식이 달라질 수 있다. CommonJS 확인용으로는 `.cjs`, ES 모듈 확인용으로는 `.mjs`를 사용해 구분했다.

**보완 확인 예제 — CommonJS 파일**

```javascript
console.log("return 이전");
return;
console.log("return 이후");
```

`.cjs` 파일 실행 결과

```txt
return 이전
```

같은 코드를 `.mjs`에서 문법 검사하면 다음 종류의 오류가 발생한다.

```txt
SyntaxError: Illegal return statement
```

객체 수정과 상품 재고 계산까지 이어서 실습하려면 중간의 `return;`을 제거하거나 주석 처리한다. 일반 함수 안에서의 `return`은 현재 함수 실행을 끝낸다는 뜻으로 사용한다.

근거: [Node.js 공식 문서 — The module wrapper](https://nodejs.org/api/modules.html#the-module-wrapper)

### 13. 종합 실습: 상품 재고 금액과 품절 상품 찾기

```javascript
const products = [
  { name: "키보드", price: 3000, stock: 3 },
  { name: "마우스", price: 5000, stock: 0 },
  { name: "모니터", price: 12000, stock: 10 },
];

let total = 0;
const soldOut = [];

for (const p of products) {
  total += p.price * p.stock;
  if (p.stock === 0) soldOut.push(p.name);
}

console.log(`재고 금액 합계: ${total.toLocaleString()}원`);
console.log(`품절 상품 : ${soldOut}`);
```

실행 결과

```txt
재고 금액 합계: 129,000원
품절 상품 : 마우스
```

#### 계산 과정

| 상품 | 가격 | 재고 | 가격 × 재고 |
| --- | --- | --- | --- |
| 키보드 | 3,000원 | 3개 | 9,000원 |
| 마우스 | 5,000원 | 0개 | 0원 |
| 모니터 | 12,000원 | 10개 | 120,000원 |
| 합계 |  |  | 129,000원 |

`for...of`로 객체 배열의 상품을 하나씩 꺼내고, `가격 × 재고 수량`을 누적한다. 재고가 0인 상품의 이름은 `soldOut` 배열에 추가한다.

여기서 계산한 값은 현재 재고의 금액 합계다. 실제 판매 내역에 따른 매출액을 계산한 것은 아니다.

`toLocaleString()`은 실행 환경의 로케일을 사용한다. 위 실행에서는 `129,000`으로 표시되었다. 한국 로케일을 명시하고 싶으면 `total.toLocaleString("ko-KR")`로 쓸 수 있다. 템플릿 리터럴의 `${soldOut}`는 배열을 문자열로 바꾸므로, 품절 상품이 여러 개라면 기본적으로 쉼표로 연결된다.

### 14. 오늘 헷갈리기 쉬웠던 부분 정리

| 확인할 부분 | 원인과 해결 |
| --- | --- |
| let을 썼다는 이유만으로 오류가 나는가? | 아니다. 선언·초기화 전에 접근하는지가 중요하다. |
| 함수에 값을 넘기면 변수 이름이 자동으로 생기는가? | 아니다. 함수 정의에 매개변수를 선언해야 그 이름으로 사용할 수 있다. |
| 함수를 전달하는 것과 호출하는 것은 같은가? | `actionFunc`는 함수 자체, `actionFunc(10)`은 호출이다. |
| 화살표 함수에서 중괄호를 쓰고 반환문을 생략했는가? | 식만 쓰는 축약형과 달리, 값을 반환하려면 `return`을 적는다. |
| const 배열·객체를 수정할 수 있는가? | 내부 값 변경은 가능하다. 변수에 다른 배열·객체를 재대입할 수 없다. |
| slice가 원본의 값을 삭제하는가? | 아니다. 선택한 범위의 새 배열을 만든다. |
| JSON 아래의 객체·재고 코드가 출력되지 않는가? | CommonJS 실행이라면 중간 `return;`에서 실행이 끝났는지 확인한다. |

위 표의 오류 예제는 개념 확인을 위해 재현한 것이다. 제공된 코드만으로 개인이 실제 겪은 오류나 해결 과정을 추가로 추정하지 않았다.

### 15. 복습 체크리스트

- [ ] `var`, `let`, `const`, 함수 선언문을 선언 전에 사용했을 때의 차이 설명하기
- [ ] `let bb = 20` 다음 출력이 정상인 이유 설명하기
- [ ] `add()`의 매개변수·인자·반환값 구분하기
- [ ] `sub()`를 화살표 함수로 바꾸기
- [ ] `loginWithId()`에 생략·`undefined`·`null`을 각각 전달해 보기
- [ ] `0 ?? 100`과 `null ?? 100`의 차이 설명하기
- [ ] 콜백으로 함수 자체를 전달하는 코드 다시 작성하기
- [ ] 배열에 값을 추가한 뒤 인덱스가 어떻게 바뀌는지 예상하기
- [ ] `slice(1, 3)`이 인덱스 3을 포함하지 않는 이유 설명하기
- [ ] 객체 속성을 추가·수정·삭제하고 JSON으로 변환하기
- [ ] 중간 `return`을 제거한 뒤 재고 합계 129,000원과 품절 상품 마우스를 확인하기

### 16. 오늘의 회고

어제는 변수·조건문·반복문으로 계산 흐름을 만들었다면, 오늘은 그 로직을 함수로 묶고 다른 함수에 전달하는 방법을 배웠다. 콜백 예제에서는 함수를 값으로 전달할 수 있다는 점과, 전달한 함수를 어느 시점에 호출하는지 구분하는 것이 중요했다.

배열과 객체를 함께 사용하면 상품 이름·가격·재고처럼 서로 관련된 데이터를 구조적으로 다룰 수 있다. 반복문에서 객체의 속성을 읽어 금액을 합산하고 품절 상품을 골라 내는 과정으로 이전 수업과 오늘 배운 내용을 연결했다.

다음 복습에서는 코드의 주석만 보고 결과를 판단하지 않고, 선언 위치·값이 전달되는 순서·반환 지점을 따라가며 결과를 먼저 예상해 보겠다. 상품 배열을 바꿔 보고 재고 금액 계산을 함수로 묶어 보는 것도 추가 연습 목표다.

### 관련 학습과 검증 기록

- 이전 학습: [12/2 TIL](2026-12-02_variables-loops-events.md)
- 기준 자료: 오늘 전달한 수업 코드. 원문의 주요 실습을 나누어 설명하고, 보완한 부분을 표시했다.
- 실행 확인: Node.js에서 콘솔 예제 22개를 독립 실행해 출력과 의도한 오류를 확인했다. 추가로 CommonJS·ES 모듈의 최상위 `return` 동작을 구분해 확인했다.
- 콘솔 출력 형식과 오류 문구의 세부 표현은 실행 환경에 따라 달라질 수 있다.

## 03. 검증 및 트러블슈팅

원문에는 Node.js 콘솔 예제 22개 독립 실행 기록이 있다. 같은 선언을 한 파일에 복사하지 않고 실행 단위를 분리한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] var, let, const와 TDZ의 차이를 작은 예제로 설명한다.
- [ ] 콜백 인수와 함수의 반환값을 구분하며 배열을 변환한다.
- [ ] JSON.stringify와 JSON.parse로 객체를 저장하고 복원해 본다.
