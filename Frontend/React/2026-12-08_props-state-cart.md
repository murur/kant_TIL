# 2026-12-08 TIL | React props·useState와 불변 장바구니

## 01. 학습 개요

- **학습일:** 2026-12-08
- **분류:** Frontend/React
- **핵심 키워드:** map, props, useState, callback, immutable, reduce
- **한 줄 요약:** 메뉴 데이터를 카드에 연결하고 장바구니 상태, 동일 메뉴 수량 증가, 합계와 조건부 렌더링을 구현했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> 어제 만든 KANT CAFE 화면에 실제 메뉴 데이터를 연결하고, 담기 버튼을 누르면 장바구니의 수량과 합계가 바뀌도록 구현했다. 오늘 새로 추가한 map·props·useState·콜백·배열 상태 갱신을 중심으로 정리한다.

- 학습일: 2026-12-08
- 기준 코드: `murur/CH2_myNameCard`의 `kant-cafe/src`
- 비교 기준: 어제 마지막 src 변경 `d2173aa` → 오늘 확인한 최신 src 변경 `d1b617f`
- 오늘 변경 파일: `App.tsx`, `MenuCard.tsx`, `practice.ts`
- 이전 기록: [12/7 TIL](2026-12-07_react-typescript-tailwind.md)

### 1. 오늘 추가한 내용

| 항목 | 어제까지의 상태 | 오늘 추가한 동작 |
| --- | --- | --- |
| 메뉴 목록 | 고정된 MenuCard를 세 번 작성 | `menus.map()`으로 데이터만큼 카드 생성 |
| 카드 내용 | 모든 카드에 아메리카노·3,000원 고정 표시 | props로 받은 이름·가격·카테고리 표시 |
| 상태 | 장바구니 안내 문구만 표시 | `useState<CartItem[]>([])`로 장바구니 관리 |
| 담기 버튼 | 클릭 동작 미연결 | 콜백으로 선택 메뉴를 App에 전달 |
| 같은 메뉴 재선택 | 처리 없음 | 기존 항목의 수량 1 증가 |
| 처음 선택한 메뉴 | 처리 없음 | 수량 1로 새 항목 추가 |
| 합계·빈 화면 | 계산·분기 없음 | 수량에 따른 합계와 빈 장바구니 안내 표시 |
| 배열 연습 | 배열·타입 기초 | `map()` 변환과 `reduce()` 누적 연습 |

설치 명령, Vite·Tailwind 연결, 기본 타입 선언과 화면 배치는 이전 기록에서 이어서 본다. `types.ts`와 `data.ts`는 어제 만든 구조를 오늘 기능에서 실제로 사용한 것이다. 스프레드 자체의 기초도 반복 설명하지 않고 장바구니 갱신과 연결되는 부분만 다룬다.

#### 오늘의 학습 목표

- `map()`으로 배열을 새로운 배열이나 JSX 목록으로 바꾼다.
- 객체와 함수를 props로 전달하고 TypeScript로 형태를 정한다.
- `useState`로 값과 화면의 변화를 연결한다.
- 이전 장바구니를 바꾸지 않고 새 배열을 반환한다.
- 동일 메뉴의 수량 증가와 새 메뉴 추가를 구분한다.
- 장바구니 데이터에서 총금액과 표시할 화면을 계산한다.

### 2. map: 배열의 각 요소를 새로운 값으로 바꾸기

#### 2-1. 숫자 배열 변환

```ts
const nums: number[] = [1, 2, 3];
const double: number[] = nums.map((n) => n * 2);
console.log(nums, double);
```

```txt
nums: [1, 2, 3]
double: [2, 4, 6]
```

`map()`은 각 요소에 콜백을 적용해 반환값들로 새 배열을 만든다. 이 예제에서 원본 nums는 그대로이고, double에 두 배로 계산한 새 값이 들어간다. 콜백의 `n`은 매번 꺼낸 배열 요소다.

#### 2-2. 객체 배열에서 이름과 표시 문구 만들기

```ts
const drinks = [
  { name: "아메리카노", price: 3000 },
  { name: "카페라떼", price: 4500 },
  { name: "레몬티", price: 4000 },
];

const names: string[] = drinks.map((drink) => drink.name);
console.log(names);

const labels: string[] = drinks.map(
  (drink) => `${drink.name} ${drink.price}원`,
);
console.log(labels);
```

```txt
["아메리카노", "카페라떼", "레몬티"]
["아메리카노 3000원", "카페라떼 4500원", "레몬티 4000원"]
```

원문의 이름 추출 주석에는 카페라떼가 빠져 있지만, 실행 코드는 세 객체를 모두 변환하므로 결과에도 세 이름이 들어간다. 오늘 예제의 `map()`은 조건에 맞는 항목만 골라내는 동작이 아니다.

#### 2-3. 메뉴 데이터를 JSX 목록으로 변환

`data.ts`의 menus를 가져온 뒤 App의 메뉴 영역에서 사용한다.

```ts
<section className="grid gap-4 sm:grid-cols-2">
  {menus.map((menu) => (
    <MenuCard key={menu.id} menu={menu} onAdd={addMenu} />
  ))}
</section>
```

각 menu 객체를 MenuCard 하나로 바꾼다. 현재 데이터는 아메리카노 3,000원, 카페라떼 4,500원, 레몬티 4,000원이며 카드도 각각의 값을 표시하게 됐다.

| 코드 조각 | 의미 |
| --- | --- |
| `menus.map(...)` | 메뉴 수만큼 JSX 생성 |
| `menu={menu}` | 현재 메뉴 객체 전달 |
| `onAdd={addMenu}` | 부모의 함수를 자식에 전달 |
| `key={menu.id}` | 목록의 각 항목을 React가 식별할 값 |
| `=> (...)` | JSX 표현식을 바로 반환하는 화살표 함수 |

중괄호 본문인 `=> { ... }`로 바꾸면 직접 `return`을 적어야 한다. `key`는 형제 항목 사이에서 고유하고 안정적인 값을 사용하며, 자식이 일반 props처럼 읽는 값은 아니다. 카드에서 사용할 id는 전달된 `menu.id`로 읽는다. [React — Rendering Lists](https://react.dev/learn/rendering-lists)

### 3. props: 부모의 데이터와 함수를 자식에 전달하기

#### 3-1. MenuCard가 받을 값의 타입

```ts
import type { Menu } from "./types";

type Props = {
  menu: Menu;
  onAdd: (menu: Menu) => void;
};
```

| 속성 | 받을 값 | 쓰는 위치 |
| --- | --- | --- |
| `menu` | Menu 형태의 객체 한 개 | 카드 이름·가격·카테고리 표시 |
| `onAdd` | Menu를 인자로 받는 함수 | 담기 버튼 클릭 처리 |

`onAdd: (menu: Menu) => void`는 Menu를 전달받아 실행하며 호출 쪽에서 사용할 반환값을 요구하지 않는 함수 타입이다. props 이름은 전달하는 쪽과 받는 쪽이 일치해야 한다.

#### 3-2. 구조 분해로 props 받기

```ts
export default function MenuCard({ menu, onAdd }: Props) {
  return (
    <article className="rounded-2xl bg-white p-5 shadow-sm">
      <div className="mb-4 rounded-xl bg-amber-100 p-8 text-center text-4xl">
        {menu.category === "coffee" ? "☕️" : "🍵"}
      </div>
      <h2 className="text-xl font-bold">{menu.name}</h2>
      <p className="mt-2 text-stone-500">{menu.price.toLocaleString()}원</p>
      <button
        className="cursor-pointer mt-4 w-full rounded-xl bg-stone-900 p-3 font-semibold text-white hover:bg-stone-700"
        onClick={() => onAdd(menu)}
      >
        담기
      </button>
    </article>
  );
}
```

`{ menu, onAdd }`는 전달받은 props 객체에서 두 속성을 꺼내 쓰는 구조 분해다. 카드 안에서 이름·가격을 고정 선언하는 대신 부모가 준 값을 읽는다. 부모는 객체뿐 아니라 함수도 props로 전달할 수 있다. [React — Passing Props](https://react.dev/learn/passing-props-to-a-component)

카테고리 표시는 삼항 연산자를 사용한다. 현재 코드는 coffee면 커피 이모지, 그 외에는 차 이모지를 표시한다. 타입에 있는 icecream까지 별도로 표시하는 분기는 아직 추가하지 않았다.

### 4. useState: 값이 바뀌면 화면도 다시 계산하기

#### 4-1. 카운터로 상태 변경 연습

App.tsx 위쪽에는 상태의 기초를 연습한 카운터가 주석으로 남아 있다. 아래는 해당 예제의 주석을 해제한 핵심 부분이다.

```ts
import { useState } from "react";

export default function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>카운트 : {count}</h1>
      <button onClick={() => setCount(count + 1)}>+1 증가</button>
      <button onClick={() => setCount(count - 1)}>-1 감소</button>
    </div>
  );
}
```

`count`는 현재 상태, `setCount`는 다음 상태를 요청하는 함수, `0`은 초기값이다. 일반 변수의 값만 바꾸는 것과 달리 setter를 호출해 React에 상태 변경을 알린다. 카운터 예제와 현재 카페 App은 각각 별도로 실행한다.

카운터의 감소 코드는 `count - 1`이므로 0 아래로 내려가는 것을 막지는 않는다. MenuCard.tsx 끝의 `// Math.max`는 메모만 있으며, 실제 하한 제한 코드로 연결되어 있지 않다.

#### 4-2. 장바구니 배열을 상태로 선언

```ts
const [cart, setCart] = useState<CartItem[]>([]);
```

| 표현 | 의미 |
| --- | --- |
| `cart` | 현재 장바구니 배열 |
| `setCart` | 장바구니 상태를 갱신하는 함수 |
| `<CartItem[]>` | 상태에 저장할 값은 CartItem 객체들의 배열 |
| `[]` | 처음에는 아무 메뉴도 담겨 있지 않음 |

상태 갱신 후에는 App의 JSX를 다시 계산하며, React가 바뀐 결과를 화면에 반영한다. `useState`는 컴포넌트의 최상위에서 호출한다. setter를 호출했다고 현재 실행 중인 코드의 상태 변수가 즉시 다른 값으로 바뀌는 것은 아니다. [React — useState](https://react.dev/reference/react/useState)

### 5. onAdd와 onClick으로 담기 기능 연결하기

App은 `addMenu`를 만들고 MenuCard에 `onAdd`로 전달한다. MenuCard는 버튼 클릭 때 선택한 menu를 인자로 넣어 이 함수를 호출한다.

```ts
// App의 메뉴 목록
<MenuCard key={menu.id} menu={menu} onAdd={addMenu} />

// MenuCard의 버튼
<button onClick={() => onAdd(menu)}>담기</button>
```

실행 순서:

1. 사용자가 특정 메뉴의 담기 버튼을 클릭한다.
2. `onClick`에 등록한 화살표 함수가 실행된다.
3. `onAdd(menu)`가 호출된다.
4. 전달된 부모 함수인 `addMenu(menu)`가 실행된다.
5. `setCart`가 다음 장바구니를 계산한다.
6. 변경된 상태를 기준으로 목록과 합계를 다시 표시한다.

| 표현 | 언제 실행되는가? |
| --- | --- |
| `onAdd={addMenu}` | 함수 자체를 자식에게 전달 |
| `onClick={() => onAdd(menu)}` | 클릭했을 때 메뉴를 넣어 호출 |
| `onClick={onAdd(menu)}` | 렌더링 중 곧바로 호출하므로 클릭 핸들러 의도와 다름 |

마지막 행은 호출과 전달을 구분하기 위한 비교 설명이다. 현재 저장소에는 올바른 화살표 함수 형태가 들어 있다.

### 6. addMenu: 같은 메뉴는 수량 증가, 새 메뉴는 추가

아래는 최신 App.tsx의 실행 로직을 유지하고 설명용 주석만 간단히 다듬은 코드다. map으로 상태 갱신하는 새 풀이를 도입하지 않고, 수업에서 작성한 for...of와 조건문 풀이를 그대로 따라간다.

```ts
function addMenu(menu: Menu) {
  setCart((prev) => {
    const next: CartItem[] = [];
    let found = false;

    for (const item of prev) {
      if (item.menu.id === menu.id) {
        next.push({ menu: item.menu, quantity: item.quantity + 1 });
        found = true;
      } else {
        next.push(item);
      }
    }

    if (!found) {
      next.push({ menu: menu, quantity: 1 });
    }

    return next;
  });
}
```

#### 6-1. prev를 받아 다음 배열 만들기

`setCart((prev) => ...)`는 이전 상태를 바탕으로 다음 상태를 계산하는 함수형 갱신이다. React가 계산 과정에 사용할 상태를 prev로 전달하고, 콜백이 반환한 next가 다음 장바구니가 된다. prev라는 이름은 개발자가 정한 매개변수 이름이다.

#### 6-2. next와 found의 역할

| 변수 | 초기값 | 맡은 역할 |
| --- | --- | --- |
| `next` | 빈 배열 | 이번 갱신에서 반환할 장바구니 구성 |
| `found` | false | 같은 메뉴를 한 번이라도 찾았는지 기록 |

`let found = false`처럼 초기값을 주면 TypeScript가 boolean으로 추론한다. `let found: boolean = false`로 적어도 된다. 반면 `let found: false`는 false만 허용하는 타입을 적은 것이고, 초기값 대입도 아니어서 현재 코드와 다르다.

#### 6-3. 반복문 안의 두 갈래

| 조건 | next에 넣는 값 | 목적 |
| --- | --- | --- |
| id가 같음 | 같은 menu와 `quantity + 1`을 담은 새 객체 | 선택한 메뉴 수량 증가 |
| id가 다름 | 기존 item | 다른 메뉴를 계속 보존 |

`next.push({ ... })`의 중괄호는 새 CartItem 객체를 만드는 문법이다. 배열의 한 칸에는 menu와 quantity가 함께 있어야 한다. `next.push(item)`을 생략하면 클릭한 메뉴와 관계없는 기존 항목들이 next에서 빠진다.

#### 6-4. 반복문 밖의 if (!found)

모든 기존 항목을 살펴봐도 같은 메뉴가 없으면 새 항목을 수량 1로 추가한다. 기존 장바구니가 비어 있으면 반복문이 한 번도 실행되지 않고, found가 false인 채 이 부분으로 들어온다.

반복문 안의 else는 '다른 기존 메뉴를 보존하기', 반복문 뒤의 `if (!found)`는 '처음 선택한 메뉴를 추가하기'다. 둘은 역할이 다르다. 새 메뉴 추가를 반복문 안의 else에서 처리하면 다른 메뉴를 만날 때마다 중복 추가할 수 있다.

#### 6-5. push를 사용해도 이전 상태가 유지되는 이유

이 코드는 이전 상태 prev에 push하지 않고, 콜백 안에서 새로 만든 next에 항목을 모은다. 수량을 바꿀 항목도 새 객체로 만들고 원래 item.quantity에는 대입하지 않는다. 따라서 prev를 수정하지 않고 새 상태를 반환한다. [React — Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)

마지막 `return next`는 다음 상태를 넘기는 핵심이다. 반환을 빼면 갱신 함수가 undefined를 반환한다. 정상적인 타입 검사에서는 이 문제를 발견할 수 있고, 검사를 거치지 않고 실행되면 cart를 배열로 사용하는 렌더링에서 문제가 생길 수 있다.

### 7. 장바구니에서 합계 계산하기

#### 7-1. 현재 실행 중인 for...of 방식

```ts
let total: number = 0;
  for (const item of cart) {
    total = total + item.menu.price * item.quantity;
  }
```

각 항목의 `가격 × 수량`을 누적한다. 이 total은 별도 상태가 아니라 cart에서 계산하는 값이다. App이 다시 렌더링될 때 0에서 시작해 현재 장바구니 기준으로 다시 계산한다.

| 메뉴 | 가격 | 수량 | 소계 |
| --- | --- | --- | --- |
| 아메리카노 | 3,000원 | 2 | 6,000원 |
| 카페라떼 | 4,500원 | 1 | 4,500원 |
| 합계 |  |  | 10,500원 |

#### 7-2. reduce로 누적값 만들기

practice.ts에는 숫자 합계를 구하는 reduce 예제가 추가됐다.

```ts
const scores = [10, 20, 30];
const scoreSum = scores.reduce((sum, score) => sum + score, 0);
```

| 처리 | 누적값 sum | 현재 score | 반환값 |
| --- | --- | --- | --- |
| 1회 | 0 | 10 | 10 |
| 2회 | 10 | 20 | 30 |
| 3회 | 30 | 30 | 60 |

마지막의 0은 누적값의 초기값이다. scoreSum은 60이지만 원문에는 이를 출력하는 console.log가 없다. 값을 눈으로 확인하려면 `console.log(scoreSum)`을 추가해 실행한다.

App.tsx에는 같은 합계를 reduce로 구하는 코드도 주석으로 남아 있다.

```ts
const total = cart.reduce(
  (sum, item) => sum + item.menu.price * item.quantity,
  0,
);
```

현재 App에서 실행되는 방식은 for...of다. reduce 방식으로 비교하려면 기존 total 계산을 대체해 실행한다. 둘을 같은 범위에 함께 선언하면 total 이름이 중복된다.

### 8. 조건부 렌더링과 장바구니 목록 표시

```ts
<aside className="h-fit rounded-2xl bg-white p-5 shadow-sm">
  <h2 className="text-lg font-bold">장바구니</h2>

  {cart.length === 0 && <p>장바구니가 비어있습니다.</p>}

  {cart.map((item) => (
    <p key={item.menu.id}>
      {item.menu.name} x {item.quantity}
    </p>
  ))}

  <p className="mt-2 font-bold pt-4 border-t">
    합계: {total.toLocaleString()}원
  </p>
</aside>
```

빈 배열일 때만 `cart.length === 0`이 true가 되어 안내 문구를 보여준다. 메뉴를 담으면 안내 문구가 사라지고 map으로 이름과 수량을 표시한다. 합계는 `toLocaleString()`으로 숫자를 읽기 쉽게 표시한다. 천 단위 구분 기호는 실행 환경의 로케일에 따라 달라질 수 있다.

화면용 목록과 합계 계산이 같은 cart를 읽기 때문에, 메뉴를 추가할 때 수량과 총금액이 함께 바뀐다.

### 9. 코드로 확인한 담기 결과

| 순서 | 동작 | 장바구니 종류 수 | 수량 | 합계 |
| --- | --- | --- | --- | --- |
| 0 | 초기 상태 | 0 | 없음 | 0원 |
| 1 | 아메리카노 담기 | 1 | 아메리카노 1 | 3,000원 |
| 2 | 아메리카노 다시 담기 | 1 | 아메리카노 2 | 6,000원 |
| 3 | 카페라떼 담기 | 2 | 아메리카노 2, 카페라떼 1 | 10,500원 |
| 4 | 레몬티 담기 | 3 | 아메리카노 2, 카페라떼 1, 레몬티 1 | 14,500원 |

정리 과정에서 저장소의 addMenu와 for 합계 로직을 추출해 별도로 실행했다. 빈 장바구니·동일 메뉴 재추가·다른 메뉴 추가·기존 두 번째 메뉴 재추가를 확인했고, 이전 배열과 객체가 바뀌지 않는지도 점검했다. 숫자 map과 reduce의 계산 결과도 확인했다.

검증은 React setter를 모의 함수로 제공한 로직 단위 실행이다. 브라우저 클릭, 실제 React 렌더링, 프로젝트 전체 빌드와 타입 검사는 이번 작업에서 실행하지 않았다. 저장소 코드는 수정하지 않았다.

### 10. 수업 코드의 질문과 주석 바로잡기

| 질문·주석 | 정리 |
| --- | --- |
| found에 boolean 타입을 생략해도 되는가? | `let found = false`는 초기값으로 boolean을 추론 |
| push 안에서 왜 중괄호로 넣는가? | menu와 quantity를 가진 CartItem 객체 한 개를 만들기 때문 |
| 다른 메뉴는 왜 다시 push하는가? | 반환할 새 배열에 기존 항목을 보존해야 하기 때문 |
| else가 있는데 왜 if (!found)가 필요한가? | 다른 기존 항목 보존과 새 메뉴 추가는 서로 다른 단계 |
| return next가 왜 필요한가? | updater가 반환한 값이 다음 상태이기 때문 |
| map으로 이름을 추출하면 두 개만 나오는가? | 현재 drinks에는 세 항목이 있어 이름도 세 개 |
| `{...item, b: 3}`은 b가 두 개 생기는가? | 같은 키는 뒤에 작성한 값으로 덮어써 최종 b는 하나 |
| Hook은 중간을 가로채는 기능인가? | 이번 코드에서는 useState를 상태를 추가하는 React Hook으로 이해 |
| MenuCard 주석의 `{name}` | 현재 실행 코드는 `{menu.name}`을 사용 |
| `// Math.max`가 있으면 음수 제한도 완료인가? | 주석 메모이며 실행되는 하한 제한 코드는 없음 |

표는 실제 저장된 질문·주석과 현재 실행 코드를 기준으로 정리했다. 오류를 겪고 해결한 과정이 확인되지 않은 항목을 개인의 오류 경험으로 덧붙이지 않았다.

### 11. 오늘의 회고와 복습

어제 분리해 둔 MenuCard에 실제 메뉴 객체를 전달하면서 하나의 컴포넌트를 서로 다른 데이터로 재사용하는 흐름을 완성했다. 숫자 배열에서 연습한 map이 React에서는 카드 목록을 만드는 데 그대로 연결됐다.

장바구니에서는 기존 상태를 직접 바꾸는 대신 다음 배열을 구성해 반환하는 과정이 중요했다. 특히 반복문 안에서 다른 메뉴를 보존하는 else와 반복문 밖에서 새 메뉴를 추가하는 if의 역할을 구분해야 한다.

props는 메뉴와 함수를 전달하고, 이벤트는 함수를 호출하며, state는 변경된 장바구니를 기억한다. 다음 복습에서는 이 연결을 코드 없이 먼저 말로 설명한 뒤, addMenu를 다시 작성해 본다.

- [ ] map 콜백의 반환값이 새 배열의 요소가 되는 과정 설명하기
- [ ] 메뉴 객체와 onAdd 함수를 props로 전달하기
- [ ] `key`, `menu`, `onAdd`의 역할 구분하기
- [ ] 함수 전달과 클릭 시 호출의 차이 설명하기
- [ ] useState의 현재 값·setter·초기값 구분하기
- [ ] 처음 담는 메뉴와 다시 담는 메뉴의 실행 흐름 따라가기
- [ ] 다른 메뉴를 보존하는 else가 필요한 이유 설명하기
- [ ] prev 대신 새 next를 만들어 반환하기
- [ ] for...of와 reduce로 같은 합계 계산하기
- [ ] 빈 장바구니 안내와 목록이 바뀌는 조건 설명하기

### 12. 비교한 자료

- 어제 기록: [12/7 TIL](2026-12-07_react-typescript-tailwind.md)
- [오늘 확인한 src 코드](https://github.com/murur/CH2_myNameCard/tree/d1b617f83830612b6c79d0c030d2a3dd007d33bd/kant-cafe/src)
- [어제 마지막 src 변경](https://github.com/murur/CH2_myNameCard/commit/d2173aad995759d3ca061b0bf3ca84e3af7abb2d)
- [오늘 오전 수업 커밋 — map·props 연결](https://github.com/murur/CH2_myNameCard/commit/8e4014d4d8fd9a3b92a92741204bc52d01ecc54c)
- [오늘 최신 수업 커밋 — 상태·담기·합계](https://github.com/murur/CH2_myNameCard/commit/d1b617f83830612b6c79d0c030d2a3dd007d33bd)
- 비교 범위는 사용자가 지정한 `kant-cafe/src`다. 다른 폴더의 과제나 설치 파일 변경을 오늘의 새 학습 내용으로 포함하지 않았다.

## 03. 검증 및 트러블슈팅

배열 상태의 이전 값을 직접 수정하지 않고 새 배열을 반환하는 구조를 확인한다. 예시 결과와 실제 브라우저 검증 범위를 구분한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 같은 메뉴를 두 번 담을 때 한 줄의 수량이 늘어나는지 계산한다.
- [ ] prev를 사용한 상태 업데이트와 직접 배열 변경을 비교한다.
- [ ] map·reduce로 장바구니 목록과 총수량·총금액을 다시 구현한다.
