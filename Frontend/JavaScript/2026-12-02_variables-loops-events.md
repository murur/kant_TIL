# 2026-12-02 TIL | JavaScript 변수·배열·조건문·반복문

## 01. 학습 개요

- **학습일:** 2026-12-02
- **분류:** Frontend/JavaScript
- **핵심 키워드:** let, const, if, for, array, DOM event
- **한 줄 요약:** JavaScript 변수, 조건·반복, 배열 집계와 클릭 이벤트를 실습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1. JavaScript 실행 환경과 HTML 연결

이전 수업에서 HTML로 콘텐츠의 구조를 만들고 CSS로 배치를 꾸몄다면, 오늘은 JavaScript로 클릭 반응과 계산을 추가했다.

| 구분 | 역할 | 오늘의 예 |
| --- | --- | --- |
| HTML | 콘텐츠와 구조 | 제목, 버튼, 문단 |
| CSS | 화면의 모양과 배치 | 이전 시간의 스타일과 레이아웃 |
| JavaScript | 동작과 처리 | 버튼 클릭, 조건 판단, 반복 계산 |

JavaScript는 브라우저에서 실행할 수 있고, Node.js를 사용하면 터미널에서도 실행할 수 있다. V8은 JavaScript 실행 엔진이며, 이를 사용하는 환경의 예로 Chrome과 Node.js가 있다. `document`와 `alert()`는 브라우저에서 사용하는 기능이므로 일반적인 Node.js 실행 환경에는 제공되지 않는다.

#### 외부 JavaScript 파일 연결

`index.html`

```txt
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>JS 기초</title>
    <script src="main.js" defer></script>
  </head>
  <body>
    <h1>Javascript Basic</h1>
  </body>
</html>
```

`main.js`

```txt
console.log("Hello, World!");
```

브라우저 개발자 도구의 Console에서 `Hello, World!`를 확인한다. 같은 JavaScript 파일을 터미널에서 실행할 때는 다음 명령을 사용한다.

```txt
node main.js
```

`src`는 불러올 파일의 경로다. 여기서 `defer`를 붙인 외부 일반 스크립트는 HTML 파싱과 함께 다운로드되고, HTML 파싱이 끝난 뒤 실행된다. 페이지의 요소를 선택하는 코드가 있다면 실행 시점을 이해하는 것이 중요하다.

#### 버튼 클릭 이벤트

영상에서 확인한 인라인 이벤트 예제다.

```txt
<button onclick="alert('Hello World')">헬로</button>
```

예상 동작: 버튼을 누르면 `Hello World` 경고창이 열린다.

아래는 영상의 `#btn` 이벤트 등록 예제와 작성 중이던 `textContent` 코드를 완성한 **복습용 보완 예제**다. 문단의 변경 문구는 정리 과정에서 추가했다.

```txt
<p id="msg">클릭하기 전</p>
<button id="btn">클릭미</button>

<script>
  const btn = document.querySelector("#btn");

  btn.addEventListener("click", () => {
    alert("클릭");
    document.querySelector("#msg").textContent = "클릭했습니다";
  });
</script>
```

| 코드 | 의미 |
| --- | --- |
| `document.querySelector("#btn")` | ID가 `btn`인 첫 번째 요소 선택 |
| `addEventListener("click", ...)` | 클릭 이벤트가 발생했을 때 실행할 코드 등록 |
| `() => { ... }` | 클릭할 때 실행할 함수를 화살표 함수로 작성 |
| `textContent = "..."` | 요소의 텍스트 변경 |

예상 동작: `클릭미`를 누르면 경고창이 뜨고, 경고창을 닫으면 문단이 `클릭했습니다`로 바뀐다. ID 선택자에는 `#`을 붙인다.

### 2. 콘솔에 값 출력하기

```txt
console.log("Hello, World!");
console.log(1 + 20);
console.log([1, 2, 3]);
```

실행 결과

```txt
Hello, World!
21
[ 1, 2, 3 ]
```

`console.log()`는 문자열뿐 아니라 계산 결과와 배열도 출력한다. 배열의 표시 방식은 브라우저 콘솔과 Node.js에서 조금 다를 수 있다.

여러 객체를 표로 확인할 때는 `console.table()`을 사용할 수 있다.

```txt
console.table([
  { 과목: "HTML", 점수: 90 },
  { 과목: "python", 점수: 80 },
  { 과목: "DB", 점수: 96 },
]);
```

표시되는 데이터

| 인덱스 | 과목 | 점수 |
| --- | --- | --- |
| 0 | HTML | 90 |
| 1 | python | 80 |
| 2 | DB | 96 |

`console.clear()`는 콘솔 화면을 정리한다. 변수나 프로그램 상태를 초기화하는 명령은 아니다.

### 3. 변수 선언: let과 const

```txt
const name = "김칸트";
let score = 80;

score = score + 15;
console.log(name);
console.log(score);
```

실행 결과

```txt
김칸트
95
```

| 선언 | 재대입 | 사용 예 |
| --- | --- | --- |
| `let` | 가능 | 점수, 반복 횟수, 누적 합계 |
| `const` | 불가능 | 다시 대입하지 않을 이름이나 기준값 |
| `var` | 가능 | 기존 코드에서 볼 수 있는 선언 방식 |

`var`도 유효한 문법이지만 `let`·\`const\`와 스코프 등의 동작이 다르다. 이번 실습은 `let`과 `const`를 중심으로 작성한다.

#### const에 다시 대입하면 발생하는 오류

영상에 실제로 표시된 오류를 재현한 예제다. 이 예제는 오류 확인을 위해 따로 실행한다.

```txt
const name = "김칸트";
name = "이재현";
```

실행 결과

```txt
TypeError: Assignment to constant variable.
```

값을 바꿔야 하는 변수는 처음부터 `let`으로 선언한다. `const`는 변수에 다른 값을 다시 대입하는 것을 막는다. 객체나 배열의 내부까지 자동으로 불변으로 만드는 의미는 아니다.

### 4. 자료형과 typeof

```txt
let age;

console.log(typeof 20);
console.log(typeof "hello");
console.log(typeof true);
console.log(typeof undefined);
console.log(typeof age);
console.log(typeof null);
```

실행 결과

```txt
number
string
boolean
undefined
undefined
object
```

| 값 | 의미 | `typeof` 결과 |
| --- | --- | --- |
| `20` | 숫자 | `"number"` |
| `"hello"` | 문자열 | `"string"` |
| `true`, `false` | 논리값 | `"boolean"` |
| `undefined` | 값이 지정되지 않은 상태를 나타내는 값 | `"undefined"` |
| `null` | 의도적으로 값이 없음을 나타낼 때 사용하는 값 | `"object"` |

`let age;`처럼 선언만 하면 값은 `undefined`다. `typeof null`이 `"object"`인 것은 JavaScript의 오래된 동작이며, `null` 자체는 원시 값이다.

### 5. 문자열 연결과 템플릿 리터럴

```txt
let course = "수영기초";
const week = 3;

console.log("강좌: " + course);
console.log(`강좌: ${course}, ${week}주`);
```

실행 결과

```txt
강좌: 수영기초
강좌: 수영기초, 3주
```

`+`로 문자열을 연결할 수 있다. 백틱으로 감싼 템플릿 리터럴에서는 `${변수 또는 계산식}`을 사용해 값을 넣는다.

```txt
let course = "수영기초";
course = "Tenies Basic";

console.log(
  course.length,
  course.toUpperCase(),
  course.toLowerCase(),
  course.includes("Basic")
);
```

실행 결과

```txt
12 TENIES BASIC tenies basic true
```

`Tenies Basic`은 강의 화면의 예제 문자열을 그대로 사용했다.

| 문법 | 의미 | 위 예제 결과 |
| --- | --- | --- |
| `course.length` | 문자열 길이 | `12` |
| `course.toUpperCase()` | 대문자로 바꾼 문자열 반환 | `TENIES BASIC` |
| `course.toLowerCase()` | 소문자로 바꾼 문자열 반환 | `tenies basic` |
| `course.includes("Basic")` | 해당 문자열 포함 여부 | `true` |

이 예제의 `length`에는 공백도 포함된다. 대소문자 변환 메서드는 원본 문자열을 직접 바꾸지 않고 새 문자열을 반환한다. `includes()`는 대소문자를 구분한다.

### 6. 숫자 변환과 산술 연산자

```txt
console.log("3" + 4);
console.log(Number("3") * 4);
console.log(Number("a3") * 4);
console.log(10 % 3);
console.log(2 ** 10);
console.log(10 / 0);
```

실행 결과

```txt
34
12
NaN
1
1024
Infinity
```

| 코드 | 결과 | 해석 |
| --- | --- | --- |
| `"3" + 4` | 문자열 `"34"` | 문자열 연결 |
| `Number("3") * 4` | 숫자 `12` | 숫자로 변환한 후 곱셈 |
| `Number("a3") * 4` | `NaN` | 문자열을 정상적인 숫자로 변환하지 못함 |
| `10 % 3` | `1` | 나머지 |
| `2 ** 10` | `1024` | 거듭제곱 |
| `10 / 0` | `Infinity` | Number 연산에서 양의 무한대 |

콘솔은 문자열 `"34"`를 따옴표 없이 보여줄 수 있다. 겉으로 보이는 출력만으로 자료형을 판단하지 말고 필요하면 `typeof`로 확인한다. `NaN`은 Not-a-Number를 뜻하지만 `typeof NaN`의 결과는 `"number"`다.

### 7. 비교 연산자와 논리 연산자

#### 느슨한 비교와 엄격한 비교

```txt
console.log(1 == "1");
console.log(1 === "1");
console.log(0 == false);
```

실행 결과

```txt
true
false
true
```

`==`는 피연산자의 자료형이 다르면 변환을 거쳐 비교할 수 있다. `===`는 자료형 변환 없이 비교하므로 숫자 `1`과 문자열 `"1"`은 다르다. 값의 자료형까지 명확하게 비교하려면 `===`를 사용한다.

#### AND, OR, NOT

```txt
const isMember = true;
const hasCoupon = false;

console.log(isMember && hasCoupon);
console.log(isMember || hasCoupon);
console.log(!isMember);
```

실행 결과

```txt
false
true
false
```

| 연산자 | 위 Boolean 예제에서의 의미 |
| --- | --- |
| `&&` | 둘 다 `true`일 때 `true` |
| `\|\|` | 하나 이상 `true`이면 `true` |
| `!` | 논리값 반전 |

참고로 JavaScript의 `&&`와 `||`는 일반적으로 피연산자 중 하나의 값을 반환한다. 위 표는 Boolean 값을 사용한 이번 실습에 대한 설명이다.

### 8. if / else if / else로 등급 구하기

```txt
const score2 = 87;
let grade;

if (score2 >= 90) {
  grade = "A";
} else if (score2 >= 80) {
  grade = "B";
} else {
  grade = "C";
}

console.log(`${score2}점은 ${grade}등급`);
```

실행 결과

```txt
87점은 B등급
```

조건은 위에서 아래로 확인하며, 처음 참이 된 분기만 실행한다. `87 >= 90`은 거짓이고 `87 >= 80`은 참이므로 `B`가 된다.

높은 점수 조건부터 검사해야 한다. `80점 이상`을 먼저 검사하면 95점도 그 분기에 들어갈 수 있다.

### 9. switch로 주말과 평일 구분하기

```txt
const day = "토";

switch (day) {
  case "토":
  case "일":
    console.log("주말");
    break;
  default:
    console.log("평일");
}
```

실행 결과

```txt
주말
```

`day`와 일치하는 `case`부터 실행한다. `"토"`와 `"일"`을 연속으로 놓아 같은 처리를 할 수 있다. `break`는 `switch`를 끝내고, `default`는 일치하는 `case`가 없을 때 실행한다.

### 10. 삼항 연산자로 값 선택하기

영상의 성인 판별 예제를 독립 실행할 수 있도록 나이 값을 함께 적었다.

```txt
const age2 = 20;
const label = age2 >= 20 ? "성인" : "미성년";

console.log(label);
```

실행 결과

```txt
성인
```

기본 형태는 `조건 ? 참일 때의 값 : 거짓일 때의 값`이다. 조건에 따라 두 값 중 하나를 선택할 때 사용할 수 있다.

여기서 20은 **조건문 연습용 기준값**이다. 여러 처리 단계를 실행하거나 분기가 복잡할 때는 `if`문으로 표현하는 편이 읽기 쉽다.

### 11. 증가·감소 연산자와 실행 순서

```txt
let a = 1;
console.log(a++);
console.log(a);

let b = 1;
console.log(++b);
console.log(b);
```

실행 결과

```txt
1
2
2
2
```

| 형태 | 순서 |
| --- | --- |
| `a++` | 현재 값을 식의 결과로 사용한 뒤 1 증가 |
| `++a` | 1 증가한 값을 식의 결과로 사용 |
| `a--` | 현재 값을 식의 결과로 사용한 뒤 1 감소 |
| `--a` | 1 감소한 값을 식의 결과로 사용 |

감소 연산자의 차이를 확인하는 보완 예제다.

```txt
let a = 2;
console.log(a--);
console.log(a);

let b = 2;
console.log(--b);
console.log(b);
```

실행 결과

```txt
2
1
1
1
```

`a++`만 한 줄로 실행하면 `a = a + 1`처럼 1 증가시킨다. 출력이나 조건식 안에서 사용할 때는 증가 전후 중 어떤 값이 사용되는지 확인해야 한다.

### 12. for문으로 정해진 횟수만큼 반복하기

```txt
for (let i = 0; i < 5; i++) {
  console.log(`${i + 1} 번째 반복`);
}
```

실행 결과

```txt
1 번째 반복
2 번째 반복
3 번째 반복
4 번째 반복
5 번째 반복
```

`for (초기식; 조건식; 증감식)`의 순서로 작성한다.

1. `let i = 0`을 한 번 실행한다.
2. `i < 5`가 참이면 반복문 내부를 실행한다.
3. 내부 실행이 끝나면 `i++`를 실행한다.
4. 다시 조건을 검사한다.

실제로 사용한 `i` 값은 0\~4이고, 화면에는 `i + 1`을 출력해 1\~5가 보인다. 조건을 `i <= 5`로 바꾸면 6번 실행된다.

### 13. while문으로 조건이 참인 동안 반복하기

```txt
let amount = 1000;
let months = 0;

while (amount < 10000) {
  amount = amount * 1.1;
  months++;
}

console.log(`${months}개월 뒤에 ${Math.round(amount)}원이 됩니다.`);
```

실행 결과

```txt
25개월 뒤에 10835원이 됩니다.
```

반복할 때마다 `amount`에 1.1을 곱하고 횟수를 1 늘린다. `10000` 이상이 되는 순간 조건이 거짓이 되어 종료한다. `Math.round()`는 출력할 숫자를 가장 가까운 정수로 반올림한다. 반복 계산을 위한 가상 예제다.

`while`은 본문을 실행하기 **전에** 조건을 검사한다. 초기값이 1000일 때 조건을 `amount < 1000`으로 쓰면 처음부터 거짓이므로 한 번도 실행하지 않는다.

#### 최대 12회에서 중단하기

마지막에 추가한 `break` 조건을 포함한 예제다.

```txt
let amount = 1000;
let months = 0;

while (amount < 10000) {
  amount = amount * 1.1;

  if (++months === 12) break;
}

console.log(`${months}개월 뒤에 ${Math.round(amount)}원이 됩니다.`);
```

실행 결과

```txt
12개월 뒤에 3138원이 됩니다.
```

`++months`로 횟수를 먼저 증가시킨 뒤 12인지 검사한다. 12번째 반복에서는 금액을 계산한 후 `break`로 종료한다. 이 코드에서는 `months++`를 별도로 또 실행하지 않는다.

### 14. for...of로 배열의 값 꺼내기

```txt
const fruits = ["사과", "바나나", "귤"];

for (const fruit of fruits) {
  console.log(fruit);
}
```

실행 결과

```txt
사과
바나나
귤
```

이번 배열 예제에서 `for...of`는 인덱스 대신 각 값을 차례로 꺼낸다. 반복마다 새로운 `fruit` 바인딩이 만들어지므로 `const`를 사용할 수 있다.

### 15. 배열의 합계·평균·최댓값 구하기

```txt
const score3 = [72, 95, 88, 64, 91];
let sum = 0;
let max = score3[0];

for (const s of score3) {
  sum += s;
  if (s > max) max = s;
}

console.log(`평균 ${sum / score3.length}, 최고 ${max}`);
```

실행 결과

```txt
평균 82, 최고 95
```

반복 과정

| 현재 점수 `s` | 누적 합계 `sum` | 최댓값 `max` |
| --- | --- | --- |
| 시작 전 | 0 | 72 |
| 72 | 72 | 72 |
| 95 | 167 | 95 |
| 88 | 255 | 95 |
| 64 | 319 | 95 |
| 91 | 410 | 95 |

- `sum += s`는 `sum = sum + s`의 축약형이다.
- `score3.length`는 배열의 원소 수인 5다.
- 평균은 `410 / 5 = 82`다.
- `max`를 첫 원소로 시작하면 모든 점수가 음수인 경우에도 비교 기준을 잡을 수 있다.

이 예제는 배열에 값이 하나 이상 있다는 전제다. 빈 배열에서는 `score3[0]`과 평균 계산을 별도로 처리해야 한다.

### 16. continue와 break

```txt
for (let i = 0; i < 10; i++) {
  if (i % 2 === 0) continue;
  if (i > 7) break;

  console.log(i);
}
```

실행 결과

```txt
1
3
5
7
```

| 문법 | 동작 |
| --- | --- |
| `continue` | 현재 반복의 남은 코드를 건너뛰고 다음 반복으로 진행 |
| `break` | 현재 반복문 종료 |

짝수는 첫 번째 조건에서 건너뛴다. 홀수인 1, 3, 5, 7은 출력하고, 9가 되면 `i > 7`이 참이므로 종료한다. `for`에서 `continue`를 만나도 증감식 `i++`는 실행된다.

코드 순서도 중요하다. 8에서는 짝수 조건 때문에 `break` 검사에 도달하지 않고, 9에서 종료한다.

### 17. 중첩 for문으로 구구단 출력하기

```txt
for (let dan = 1; dan < 10; dan++) {
  let line = "";

  for (let n = 1; n <= 9; n++) {
    line += `${dan}x${n}=${dan * n}  `;
  }

  console.log(line);
}
```

실행 결과

```txt
1x1=1  1x2=2  1x3=3  1x4=4  1x5=5  1x6=6  1x7=7  1x8=8  1x9=9
2x1=2  2x2=4  2x3=6  2x4=8  2x5=10  2x6=12  2x7=14  2x8=16  2x9=18
3x1=3  3x2=6  3x3=9  3x4=12  3x5=15  3x6=18  3x7=21  3x8=24  3x9=27
4x1=4  4x2=8  4x3=12  4x4=16  4x5=20  4x6=24  4x7=28  4x8=32  4x9=36
5x1=5  5x2=10  5x3=15  5x4=20  5x5=25  5x6=30  5x7=35  5x8=40  5x9=45
6x1=6  6x2=12  6x3=18  6x4=24  6x5=30  6x6=36  6x7=42  6x8=48  6x9=54
7x1=7  7x2=14  7x3=21  7x4=28  7x5=35  7x6=42  7x7=49  7x8=56  7x9=63
8x1=8  8x2=16  8x3=24  8x4=32  8x5=40  8x6=48  8x7=56  8x8=64  8x9=72
9x1=9  9x2=18  9x3=27  9x4=36  9x5=45  9x6=54  9x7=63  9x8=72  9x9=81
```

바깥쪽 반복문은 1\~9단을 정하고, 안쪽 반복문은 각 단에서 곱할 수 1\~9를 바꾼다. 곱셈식은 총 `9 × 9 = 81`개 만들어지고, `console.log()`는 단마다 한 번씩 총 9번 실행된다.

`line`을 바깥 반복문 내부에서 빈 문자열로 다시 선언해야 새 단을 시작할 때 이전 단의 내용이 섞이지 않는다.

### 18. 코드와 결과를 확인할 때 주의한 점

#### 화면에서 확인한 오류와 작성 중인 코드

아래 내용은 제공한 영상에서 확인한 장면을 기준으로 정리했다. 개인이 겪은 오류 경험을 별도로 추정하지 않았다.

| 장면 | 원인 또는 확인 사항 | 정리한 방법 |
| --- | --- | --- |
| `const` 변수에 다시 대입한 뒤 TypeError 표시 | 상수 바인딩에 재대입 | 바꿀 값은 `let`으로 선언 |
| `document.querySelector("msg").textContent` 작성 중 | ID 선택에는 `#`이 필요하고, 텍스트를 바꾸려면 대입 필요 | 보완 예제에서 `"#msg"`와 대입문 사용 |
| 문자열을 숫자로 바꾸는 예제 | `Number("3")`과 `Number("a3")`의 결과가 다름 | 각각 `12`, `NaN`으로 독립 실행해 확인 |
| 편집한 소스와 콘솔에 남은 출력이 다른 장면 | 이전 실행 결과가 남아 있을 수 있음 | 저장·실행한 코드와 출력의 대응 확인 |

#### 독립 실행과 브라우저 실행 구분

문서의 각 JavaScript 블록은 **독립 실행 예제**다. 같은 이름의 `const`나 `let`을 사용하는 블록이 있으므로, 전체를 한 파일에 그대로 이어 붙이면 중복 선언 오류가 날 수 있다. 복습할 블록 하나를 `main.js`에 넣어 실행한다.

DOM 예제는 버튼과 문단이 있는 HTML에서 확인한다. 콘솔 계산 예제는 Node.js에서도 확인할 수 있다.

검증 범위: 문서의 콘솔 예제 21개를 각각 실행해 출력과 오류를 확인했다. `console.table()`은 데이터 구성을 표로 옮겼으며, 브라우저 이벤트 동작은 실제 브라우저에서 별도로 실행 검증하지 않았다.

## 03. 검증 및 트러블슈팅

원문 콘솔 예제 21개가 독립 실행 기준으로 확인되었으며 브라우저 이벤트는 별도 실행 검증 대상이다. 같은 파일에 const를 반복 선언하지 않는다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] let과 const의 재할당 가능 여부를 설명한다.
- [ ] 조건문과 반복문으로 배열의 특정 값과 합계를 출력한다.
- [ ] 버튼 클릭으로 화면 문구를 변경하고 콘솔 오류를 확인한다.
