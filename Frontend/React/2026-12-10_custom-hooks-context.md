# 2026-12-10 TIL | React 커스텀 훅·Context와 API 대체

## 01. 학습 개요

- **학습일:** 2026-12-10
- **분류:** Frontend/React
- **핵심 키워드:** useToggle, useCart, useContext, localStorage, fallback
- **한 줄 요약:** 상태 로직을 커스텀 훅으로 분리하고 API 실패 대체 메뉴, 주문 후 비우기, 고객 Context를 실습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

**기록 범위:** 2026년 12월 10일 수업 종료까지 GitHub `main`에 올라온 `kant-cafe` 커밋 3개를 오래된 순서대로 정리했다. 이번 1차 기록은 코드 기준이며 강의 영상은 아직 반영하지 않았다.

### 1. 오늘 실습의 흐름

먼저 하트 버튼을 눌러 켜고 끄는 작은 실습으로 커스텀 훅을 만들어 봤다.<br>그다음 카페 앱의 장바구니 상태와 동작을 `useCart`로 옮겨, 화면을 그리는 코드와 장바구니 규칙을 분리했다.<br>마지막에는 API가 실패해도 메뉴가 보이게 하고, 주문 후 장바구니를 비우고, Context로 고객 정보를 표시했다.

| 커밋 | 바뀐 내용 |
| --- | --- |
| [78c7ca5 · hook폴더 생성](https://github.com/murur/CH2_myNameCard/commit/78c7ca5e7d2da3f6f1f833c805db48a325ec71d9) | `useToggle.ts`와 하트 버튼을 그리는 `Test.tsx`를 추가했다. |
| [1a1827a · 파일 재배치](https://github.com/murur/CH2_myNameCard/commit/1a1827a7357f2ab7f5741c0f301f0222ce9b03aa) | `useCart`를 구현하고 컴포넌트·데이터·타입을 폴더별로 나눴다. 장바구니 비우기 버튼을 추가했다. |
| [904ce85 · 오늘 수업 완료](https://github.com/murur/CH2_myNameCard/commit/904ce853e8d5fe24de1ad05d489df567c01f883b) | API 실패 시 예제 메뉴를 표시하고, 주문 후 비우기를 고쳤다. Context로 고객 이름과 등급을 표시했다. |

### 2. 하트 버튼으로 커스텀 훅 이해하기

#### STEP 1. on/off 상태와 바꾸는 함수를 useToggle로 묶기

```ts
import { useState } from "react";

export function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = () => setOn((prev) => !prev);

  return { on, toggle };
}
```

`useToggle()`을 호출하면 초기값을 전달하지 않았으므로 `false`에서 시작한다.<br>`useState(initial)`에서 `on`은 현재 상태이고, `setOn`은 다음 상태를 지정하는 함수다.<br>`toggle`은 이전 상태를 받아 `!prev`를 반환한다.<br>따라서 이전 값이 `false`이면 `true`, `true`이면 `false`가 된다. 이전 상태에 따라 다음 값을 정하므로 `setOn((prev) => !prev)`처럼 함수로 전달했다.<br>밖으로는 화면에 필요한 현재 값 `on`과 클릭할 때 쓸 `toggle`만 반환한다. 같은 훅을 다른 버튼에서 써도 상태는 호출마다 따로 관리된다.

#### STEP 2. Test.tsx에서 상태를 화면과 연결하기

```ts
const { on, toggle } = useToggle();

return (
  <div>
    <button onClick={toggle}>{on ? "❤️" : "🤍"}</button>
  </div>
);
```

1. 처음에는 `on`이 `false`이므로 `🤍`가 표시된다.
2. 버튼을 클릭하면 `onClick`에 넘긴 `toggle`이 실행된다.
3. `false`가 `true`로 바뀌면 React가 다시 렌더링하고 `❤️`가 표시된다.
4. 다시 클릭하면 `true`가 `false`가 되어 `🤍`로 돌아간다.

**커밋에서 확인한 실행 진입점:** `Test.tsx`는 추가했지만 최종 커밋에서도 `main.tsx`가 `<App />`을 렌더링한다.<br>하트 실습 화면만 보려면 `main.tsx`에서 `Test`를 가져오고 렌더링 대상을 `<Test />`로 바꿔야 한다. `Test`를 import하는 것만으로는 첫 화면이 바뀌지 않는다.

### 3. 장바구니를 useCart로 분리하기

어제는 장바구니 읽기, 저장, 추가, 합계 계산이 `App.tsx` 안에 있었다.<br>오늘은 그 동작을 `hooks/useCart.ts`에 모으고, `App`은 훅이 돌려주는 결과로 화면을 그리도록 바꿨다.<br>메뉴 API 요청, 검색어, 주문자 이름은 그대로 `App`에 남았다.

```ts
const { cart, addMenu, total, clearCart } = useCart();
```

#### STEP 1. 브라우저에 저장된 장바구니를 처음에 읽기

```ts
const KANT_CART: string = "kant-cart";

function loadCart(): CartItem[] {
  const savedCart = localStorage.getItem(KANT_CART);
  return savedCart ? JSON.parse(savedCart) : [];
}

const [cart, setCart] = useState<CartItem[]>(loadCart);
```

저장값이 있으면 `JSON.parse`로 문자열을 배열로 되돌린다. 없으면 빈 배열에서 시작한다.<br>`loadCart()`의 결과를 넘기지 않고 함수 자체를 넘겼다. React가 초기 상태를 만들 때 이 함수를 호출하므로 렌더링할 때마다 저장소를 다시 읽을 필요가 없다.<br>그 뒤 `cart`가 바뀌면 `useEffect(..., [cart])`가 `JSON.stringify(cart)`로 배열을 문자열로 바꿔 같은 키에 저장한다. 읽을 때는 `parse`, 저장할 때는 `stringify`가 필요하다.

#### STEP 2. 처음 담는 메뉴와 이미 담긴 메뉴를 나누기

```ts
function addMenu(menu: Menu) {
  setCart((prev) => {
    const exists = prev.some((item) => item.menu.id === menu.id);

    if (exists) {
      return prev.map((item) =>
        item.menu.id === menu.id
          ? { ...item, quantity: item.quantity + 1 }
          : item,
      );
    }

    return [...prev, { menu, quantity: 1 }];
  });
}
```

1. 메뉴 카드의 담기 버튼이 `onAdd(menu)`를 호출한다. `App`이 `onAdd={addMenu}`를 넘겼으므로 클릭한 메뉴가 훅으로 전달된다.
2. `some`은 이전 장바구니에 같은 `menu.id`가 하나라도 있는지 확인한다.
3. 있으면 `map`으로 새 배열을 만든다. 같은 ID의 항목만 `{ ...item, quantity: item.quantity + 1 }`로 교체하고, 나머지는 그대로 옮긴다.
4. 없으면 `[...prev, { menu, quantity: 1 }]`로 기존 항목 뒤에 새 항목을 붙인다.

예를 들어 빈 장바구니에 3,000원짜리 아메리카노를 한 번 담으면 수량이 1인 항목이 생긴다.<br>같은 메뉴를 다시 담으면 새 줄이 생기는 대신 같은 항목의 수량이 2가 된다.<br>두 경우 모두 이전 배열을 직접 수정하지 않고 다음 배열을 반환한다.

#### STEP 3. reduce로 합계 계산하기

```ts
const total = cart.reduce(
  (sum, item) => sum + item.menu.price * item.quantity,
  0,
);
```

어제 `App.tsx`의 `for` 반복문으로 계산하던 합계를 오늘은 `useCart`에서 `reduce`로 계산했다.<br>두 번째 인자 `0`이 누적 합계의 시작값이다.<br>예를 들어 아메리카노 3,000원 2잔, 레몬티 4,000원 1잔을 담으면 `0 → 6,000 → 10,000`원 순서로 누적된다.<br>장바구니가 비어 있으면 처리할 항목이 없어 시작값 `0`이 그대로 반환된다.<br>합계를 별도 상태에 다시 저장하지 않고 현재 `cart`에서 계산하므로 수량을 바꿀 때 합계도 함께 따라간다.

#### STEP 4. 직접 비우기와 주문 후 비우기의 차이

`clearCart()`는 `setCart([])`로 장바구니를 빈 배열로 교체한다.<br>직접 비우기 버튼의 `onClick={clearCart}`는 함수를 React에 넘기는 코드다. 클릭이 일어나면 React가 그 함수를 실행한다.<br>비워진 뒤 코드상 합계는 0원이 되고, `[cart]` 효과가 빈 배열을 저장한다. 장바구니가 비어 있으면 버튼도 비활성화된다.

반면 두 번째 커밋의 주문 함수 안에는 `clearCart;`라고 적혀 있었다. 함수 이름을 평가하기만 하므로 이 줄에서는 아무 일도 일어나지 않는다.<br>마지막 커밋에서 주문 함수 안을 `clearCart();`로 고쳐 실제로 호출하도록 했다.<br>최종 코드에는 고객 이름을 넣은 완료 알림은 있지만 실제 주문을 서버에 보내는 코드는 아직 없다.

### 4. 파일을 역할별로 나누고 import 경로 다시 확인하기

| 옮긴 위치 | 역할 |
| --- | --- |
| `src/components/MenuCard.tsx` | 메뉴 이름·가격 표시와 담기 버튼 |
| `src/hooks/useToggle.ts`, `src/hooks/useCart.ts` | 화면에서 재사용할 상태와 동작 |
| `src/lib/cafeType.ts` → `src/lib/cafeTypes.ts` (최종 커밋) | `Category`, `Menu`, `CartItem` 타입 |
| `src/data/menus.ts` | 로컬 예제 메뉴 데이터. 최종 코드에서 API 요청 실패 시 대신 사용한다. |
| `kant-cafe/practice.ts` | TypeScript와 배열 메서드 연습 파일. `tsconfig.app.json`의 include에 추가했다. |

상대경로는 **import를 작성한 파일의 위치**에서 시작하므로 파일을 옮기면 경로도 함께 고쳐야 한다.<br>`App.tsx`는 `src` 바로 아래에 있으므로 최종 경로인 `./lib/cafeTypes`로 접근한다.<br>`MenuCard.tsx`와 `menus.ts`는 각각 `components`, `data`에 있으므로 한 칸 위인 `src`로 올라간 뒤 `../lib/cafeTypes`로 접근해야 한다.

### 5. 마지막 커밋: 주문 수정, API 대체 메뉴, 고객 Context

#### STEP 1. API가 실패해도 메뉴를 표시하기

```ts
try {
  const res = await fetch("/api/menus.json", { cache: "no-store" });
  if (!res.ok) throw new Error(`메뉴 요청 실패 (${res.status})`);
  const data: Menu[] = await res.json();
  setRemoteMenus(data);
} catch (e) {
  setRemoteMenus(menus);
  setError(e instanceof Error ? e.message : "알 수 없는 오류");
} finally {
  setLoading(false);
}
```

성공하면 서버에서 받은 메뉴를 그대로 쓴다.<br>HTTP 응답이 실패하거나 fetch·JSON 처리 중 예외가 나면 `catch`로 들어간다.<br>이번에 추가한 `setRemoteMenus(menus)`는 메뉴 상태에 아메리카노·카페라떼·레몬티 세 가지 로컬 예제 메뉴를 넣는다.<br>오류 문구도 남기므로 예를 들어 서버가 502를 반환하면 화면에 실패 메시지와 예제 메뉴가 함께 보이는 구조다.<br>성공·실패 어느 쪽이든 마지막에 로딩을 끈다.

검색은 원래 사용하던 `remoteMenus`에서 그대로 동작한다.<br>실패 후 검색창에 `라떼`를 입력하면 예제 목록에서도 카페라떼만 남는다.<br>목록을 렌더링하는 쪽에 API 성공·실패 조건을 두 번 쓸 필요 없이, 같은 상태에 어떤 데이터를 넣을지만 정한 것이다.

#### STEP 2. 주문 후 비우기가 실제로 실행되도록 고치기

```ts
if (cart.length === 0) {
  alert("장바구니가 비었습니다.");
  return;
}

clearCart();
alert(`${customer}님, 주문이 완료되었습니다.`);
```

두 번째 커밋의 `clearCart;`는 함수를 가리키기만 했다.<br>세 번째 커밋의 `clearCart();`는 실제로 실행한다.<br>예를 들어 총 6,000원인 장바구니로 주문 폼을 제출하면, 코드상 장바구니가 빈 배열로 바뀌고 다음 렌더링에서 합계가 0원이 된다.<br>장바구니 변경 감지 효과가 실행되면 `localStorage`의 `kant-cart`에도 빈 배열이 저장된다.<br>이 완료 메시지는 프런트엔드 실습 결과이며 주문을 서버에 전송하는 기능은 아직 없다.

#### STEP 3. createContext로 고객 정보를 만들고 useContext로 읽기

```ts
import { createContext, useContext } from "react";

type Customer = { name: string; grade: "일반" | "VIP" };

const CustomerContext = createContext<Customer>({
  name: "손님",
  grade: "일반",
});

function CustomerProps() {
  const customer = useContext(CustomerContext);
  return <p>{customer.name}님 ({customer.grade})</p>;
}

export function CustomerInfo() {
  const loginUser: Customer = { name: "김칸트", grade: "VIP" };

  return (
    <CustomerContext value={loginUser}>
      <CustomerProps />
    </CustomerContext>
  );
}
```

1. `Customer` 타입으로 이름은 문자열, 등급은 `일반` 또는 `VIP`만 받도록 정했다.
2. `createContext`의 `손님 / 일반`은 상위에 값을 제공하는 컴포넌트가 없을 때 쓰는 기본값이다.
3. `CustomerInfo`가 `value={loginUser}`로 감싸면 안쪽 `CustomerProps`는 `useContext(CustomerContext)`로 그 값을 읽는다. 따라서 현재 코드에서 헤더에 표시될 값은 `김칸트님 (VIP)`다.
4. `App`은 헤더에 `<CustomerInfo />`만 추가했다. 이 고객은 코드에 넣은 실습용 데이터로 실제 로그인과 연결되지 않았고, 주문 폼의 `customer` 입력값도 별개다.

이 실습에서 커스텀 훅은 **상태와 그 상태를 바꾸는 로직을 묶는 데** 쓰고, Context는 **아래 컴포넌트가 값을 props로 하나씩 전달받지 않고 읽게 하는 데** 썼다.

#### STEP 4. 장바구니 훅이 돌려주는 값의 타입을 정하기

```ts
export type CartStore = {
  cart: CartItem[];
  total: number;
  addMenu: (menu: Menu) => void;
  clearCart: () => void;
};

export function useCart(): CartStore {
  // 내부 상태·저장·계산 로직 생략.
  return { cart, addMenu, total, clearCart };
}
```

`CartStore`는 훅 바깥에 어떤 값과 함수를 제공하는지 명시한다.<br>`App`은 여전히 훅을 직접 호출한다. 이번 커밋에는 장바구니 Context가 연결되지는 않았고, Context 실습이 적용된 곳은 고객 정보다.

### 6. 최종 커밋까지 확인한 것과 다음 점검

- **해결:** 주문 함수에서 `clearCart()`를 호출한다. `data/menus.ts`도 `../lib/cafeTypes`를 바라보도록 수정했다.
- **남은 경로:** `src/components/MenuCard.tsx`는 아직 `./types`를 가리킨다. 최종 커밋에 그 위치의 파일은 없고, 타입은 `src/lib/cafeTypes.ts`에 있다. 빌드 전에 `../lib/cafeTypes`로 바꿀 부분이다. 타입 전용 import라 개발 화면이 열려도 타입 검사를 거치는 빌드는 막힐 수 있다.
- **복습 포인트:** 검색 결과는 순서나 개수가 바뀐다. 현재 메뉴 카드의 `key={i}` 대신 `key={menu.id}`를 쓰면 같은 메뉴를 안정적으로 식별할 수 있다.
- **검증 범위:** 커밋 3개와 최종 파일의 소스를 확인했다. 예시 화면 및 상태는 코드 흐름을 읽어 정리한 것이며, 이 최종 커밋의 빌드와 API·주문 화면 동작은 실행하지 않았다.

## 03. 검증 및 트러블슈팅

최종 소스의 타입 import 경로와 메뉴 ID 충돌 가능성을 확인할 항목으로 남겼다. 빌드·API·주문 브라우저 동작은 당시 별도 검증하지 않았다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] useToggle의 반환값과 useCart의 책임을 설명한다.
- [ ] API 정상 및 실패 조건에서 메뉴 표시와 장바구니 비우기를 각각 테스트한다.
- [ ] Context Provider 범위 안의 컴포넌트가 고객 정보를 읽는 흐름을 직접 따라간다.
