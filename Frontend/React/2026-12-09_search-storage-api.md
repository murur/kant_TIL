# 2026-12-09 TIL | React 메뉴 검색·localStorage·API 연동

## 01. 학습 개요

- **학습일:** 2026-12-09
- **분류:** Frontend/React
- **핵심 키워드:** query, filter, includes, localStorage, fetch, Vite proxy
- **한 줄 요약:** 메뉴 검색, 장바구니 저장·주문 폼 및 Python 서버 메뉴 API 연동을 구현했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 시작하기: VS Code 새 창 열기

Mac에서 VS Code가 활성화된 상태로 \*\*`⌘ + ⇧ + N` (Command + Shift + N)\*\*을 누르면 새 VS Code 창이 열린다. 기존 작업 창은 그대로 두고 새 프로젝트를 별도 창에서 열 때 유용하다.

### 오늘의 핵심

세 커밋에서 같은 카페 화면을 단계별로 발전시켰다.

| 커밋 | 바뀐 부분 | 복습 질문 |
| --- | --- | --- |
| `7644e4c` | 입력값으로 메뉴 카드 검색 | 왜 검색 결과를 별도 상태에 넣지 않을까? |
| `e9a7c4a` | 장바구니 저장·복원과 주문 폼 | 화면 상태와 브라우저 저장소는 언제 각각 바뀔까? |
| `e5d1793` | 메뉴를 서버에서 읽도록 전환 | 검색 방식은 유지하면서 데이터 출처만 어떻게 바꿨을까? |

기존 KANT 카페 화면에 메뉴 이름 검색을 붙였다. 장바구니나 원본 메뉴 배열을 수정하는 대신, 입력한 검색어에 맞는 메뉴만 골라 카드로 보여준다.

### 1. 검색창 입력을 상태로 관리하기

`App.tsx`에서 검색어의 초깃값을 빈 문자열로 두었다. `value={query}`는 현재 상태를 입력칸에 보여주고, `onChange`는 입력이 바뀔 때마다 `e.target.value`를 상태에 저장한다. 그래서 검색 버튼을 따로 누르지 않아도 목록이 바뀐다.

```ts
const [query, setQuery] = useState("");

<input
  placeholder="메뉴검색"
  value={query}
  onChange={(e) => setQuery(e.target.value)}
/>
```

### 2. 일치하는 메뉴만 카드로 그리기

```ts
const filtered = menus.filter((menu) => menu.name.includes(query.trim()));

{filtered.map((menu) => (
  <MenuCard key={menu.id} menu={menu} onAdd={addMenu} />
))}
```

`trim()`은 검색어 앞뒤의 공백만 없앤다. `includes()`는 메뉴 이름에 그 문자열이 들어 있는지 확인하고, `filter()`는 조건에 맞는 메뉴를 새 배열로 돌려준다. 마지막으로 `map()`이 그 배열을 카드로 바꾼다. `filtered`는 `menus`와 `query`로 계산할 수 있어서 따로 상태로 저장하지 않았다.

### 3. 메뉴 데이터와 배열 실습

- `data.ts`: 바닐라라떼, 캐모마일티, 자몽티를 추가해 메뉴가 3개에서 6개로 늘었다.
- `practice.ts`: `[5, 12, 20, 31]`에서 18 이상만 걸러 `[20, 31]`을 얻는 연습을 추가했다. 메뉴 배열에서는 이름에 `카`가 포함된 항목을 고른 뒤 `map()`으로 이름만 뽑아 `["아메리카노", "카페모카"]`를 얻는다.
- `App.tsx`: `some()`으로 장바구니에 같은 메뉴 ID가 있는지 확인하고, 있으면 `map()`으로 수량을 올리고 없으면 새 항목을 붙이는 대안도 주석으로 남겼다. 실제 담기 동작은 기존 함수 그대로다.

#### 배열 실습: 걸러내기와 바꾸기는 다르다

```ts
const adults = [5, 12, 20, 31].filter((age) => age >= 18);
```

`20`과 `31`만 조건을 통과하므로 결과는 `[20, 31]`이다. 메뉴 검색에도 같은 생각을 적용했다. `filter()`는 메뉴 객체 중에서 남길 것을 정하고, `map()`은 남은 객체를 카드나 이름 문자열로 바꾼다. 원본 배열에서 메뉴를 지우는 작업이 아니므로, 검색어를 지우면 다시 전체 목록을 그릴 수 있다.

### 4. 검색 조건 검증

커밋의 메뉴 데이터와 같은 필터 조건으로 아래 결과를 확인했다. 브라우저 전체 동작을 테스트한 것은 아니다.

| 입력 | 필터 결과 |
| --- | --- |
| 빈칸 또는 공백만 | 전체 6개 메뉴 |
| `라떼` | 카페라떼, 바닐라라떼 |
| `레몬` | 레몬티 |
| `초코` | 일치하는 메뉴 없음 |

검색어가 비어 있으면 모든 문자열에 빈 문자열이 포함된 것으로 처리되어 전체 목록이 보인다. 검색 결과가 없을 때 카드 목록은 비지만, 별도 안내 문구는 이번 커밋에 추가하지 않았다.

### 복습 포인트

`query`는 입력에 따라 바뀌는 상태이고, `filtered`는 그때그때 계산되는 결과다. 목록이 이상하면 입력값 → 필터 조건 → 카드 렌더링 순서로 확인할 수 있다.

출처: [12월 9일 09:44 KST 커밋 · 검색어 창 생성 방법](https://github.com/murur/CH2_myNameCard/commit/7644e4c6c2dd8917e8f8f54764c26fc041711337)

### 추가 실습: 장바구니 저장과 주문 폼

#### 새로고침해도 장바구니 유지하기

```ts
const [cart, setCart] = useState<CartItem[]>(() => {
  const savedCart = localStorage.getItem(KANT_CART);
  return savedCart ? JSON.parse(savedCart) : [];
});

useEffect(() => {
  try {
    localStorage.setItem(KANT_CART, JSON.stringify(cart));
  } catch (error) {
    console.warn("저장 실패", error);
  }
}, [cart]);
```

- 처음 열기: `localStorage`에서 `kant-cart` 키로 문자열을 찾는다. `JSON.parse()`는 저장된 문자열을 장바구니 배열로 되돌리는 데 쓴다.
- 메뉴 담기: `setCart()`로 화면 상태가 바뀌면 `[cart]`를 지켜보는 효과가 실행된다. `JSON.stringify()`는 배열을 저장 가능한 문자열로 바꾼다.
- 주문 후: `setCart([])`로 비우면 같은 효과가 빈 배열도 저장한다. 따라서 그 저장이 성공했다면 새로고침 후에도 빈 상태다.

`useState`의 초깃값을 함수로 넘겨 화면이 처음 열릴 때 `localStorage`에서 `kant-cart`를 읽는다. 저장값이 있으면 `JSON.parse()`로 배열을 복원하고, 없으면 빈 배열로 시작한다. `useEffect(..., [cart])`는 처음 화면이 그려진 뒤와 장바구니가 바뀔 때 실행된다. 배열을 `JSON.stringify()`로 문자열로 바꿔 같은 키에 저장하고, 저장에 실패하면 콘솔에 경고를 남긴다. 현재 예외 처리는 **저장** 쪽에만 있어서, 읽어 온 JSON이 깨졌을 때의 처리는 아직 없다.

#### 주문자 이름 받기와 제출 처리

```ts
<form onSubmit={submitOrder}>
  <input
    placeholder="이름"
    required
    value={customer}
    onChange={(e) => setCustomer(e.target.value)}
  />
  <button disabled={cart.length === 0}>주문 확인</button>
</form>
```

이름이 아예 비어 있으면 브라우저가 `required`로 제출을 막고, 장바구니가 비어 있으면 버튼이 비활성화된다. 공백만 입력하는 것까지 막는 `customer.trim()` 조건은 주석 상태라 현재 적용되지 않는다. `preventDefault()`는 입력 조건을 검사하는 함수가 아니라, 제출 시 브라우저의 기본 이동을 막는 함수다. 주문 완료 알림은 화면에서의 처리 결과이고 실제 주문이 서버에 접수됐다는 뜻은 아니다.

이름 입력란은 `customer` 상태와 연결했다. 제출할 때 `e.preventDefault()`로 페이지가 새로고침되는 기본 동작을 막는다. 이름 입력란에 `required`를 붙였고, 장바구니가 비면 주문 버튼을 비활성화한다. 제출 함수에서도 빈 장바구니를 한 번 더 확인한다. 정상 제출 시에는 장바구니를 비우고 주문자 이름이 들어간 안내창을 띄운다. 장바구니가 비워지면 저장 효과도 다시 실행된다. **서버로 보내는 부분은 아직 TODO**다.

#### 합계 계산 방식 변경

```ts
let total: number = 0;
for (let i: number = 0; i < cart.length; i++) {
  const item: CartItem = cart[i];
  total = total + item.menu.price * item.quantity;
}
```

예를 들어 3,000원짜리 아메리카노 2개와 4,500원짜리 카페라떼 1개면 `6,000 + 4,500 = 10,500원`이다. `i`는 배열 속 위치이고, 가격과 수량은 `cart[i]`에서 꺼낸다.

`for...of`를 인덱스 기반 `for`로 바꿔 `cart[i]`에서 항목을 꺼낸다. 단가 × 수량을 누적하는 계산 자체는 그대로다.

**복습 체크:** 메뉴를 담고 새로고침했을 때 복원되는지, 이름을 넣고 주문하면 장바구니가 비워지는지, 빈 장바구니에서는 주문 버튼이 눌리지 않는지 확인해 보기.

출처: [12월 9일 11:14 KST 커밋 · 주문 관련 생성](https://github.com/murur/CH2_myNameCard/commit/e9a7c4ab98185295c813c25149dc93e3326b2635)

### 추가 실습: 파이썬 서버에서 메뉴 불러오기

#### 메뉴 데이터의 출처 바꾸기

이전에는 `menus.filter(...)`로 코드에 적힌 배열을 검색했다. 마지막 커밋에서는 아래처럼 대상 배열만 바꿨다.

```ts
const filtered = remoteMenus.filter((menu) =>
  menu.name.includes(query.trim()),
);
```

처음에는 `remoteMenus`가 빈 배열이라 카드가 없다. 메뉴 요청이 성공해 `setRemoteMenus(data)`가 호출되면 화면이 다시 그려지고, 그때 사용자가 이미 입력한 검색어가 있으면 서버에서 받은 메뉴에도 그대로 적용된다.

카드에 보여줄 메뉴를 더 이상 `data.ts`의 고정 배열에서 가져오지 않는다. 화면이 처음 그려진 뒤 `useEffect(..., [])` 안에서 `fetch("/api/menus.json", { cache: "no-store" })`로 요청한다. 응답이 정상이라면 `await res.json()`으로 데이터를 읽고 `setRemoteMenus(data)`에 저장한다. 기존 검색 조건은 그대로 두고, 필터 대상만 `menus`에서 `remoteMenus`로 바꿨다. 앞에서 확인한 메뉴 6개는 검색창을 처음 붙였을 때의 데이터이며, 최종 화면의 메뉴는 서버 응답에 따라 달라진다.

#### 불러오는 중과 실패 상태 보여주기

```ts
useEffect(() => {
  async function load() {
    try {
      const res = await fetch("/api/menus.json", { cache: "no-store" });
      if (!res.ok) throw new Error(`메뉴 요청 실패 (${res.status})`);
      const data: Menu[] = await res.json();
      setRemoteMenus(data);
    } catch (e) {
      setError(e instanceof Error ? e.message : "알 수 없는 오류");
    } finally {
      setLoading(false);
    }
  }
  load();
}, []);
```

- `await fetch(...)`: 서버의 응답을 기다린다. `cache: "no-store"`는 브라우저 HTTP 캐시를 사용하지 않도록 지정한다.
- `res.ok`: HTTP 404처럼 서버가 오류 응답을 보내도 `fetch()` 자체는 응답을 돌려줄 수 있어서, 성공 응답인지 별도로 검사한다.
- `await res.json()`: 정상 응답의 본문을 자바스크립트 값으로 읽는다. 본문이 JSON이 아니면 여기서도 실패할 수 있다.
- `finally`: 성공했든 실패했든 로딩 표시를 끝낸다. 화면에서는 `loading && ...`, `error && ...`로 필요한 문구만 그린다.

요청이 진행되는 동안에는 `loading`으로 안내 문구를 보여준다. `res.ok`가 거짓이면 응답 상태 코드를 포함한 오류를 만들고, `catch`에서 화면에 표시할 메시지를 저장한다. 성공 여부와 관계없이 `finally`에서 `setLoading(false)`를 호출해 로딩 문구를 끝낸다.

#### Vite 개발 서버에서 요청 전달하기

```ts
server: {
  proxy: {
    "/api": "http://localhost:8000",
  },
},
```

브라우저는 프런트엔드 주소에서 `/api/menus.json`을 요청하고, Vite가 개발 중 그 요청을 8000번 포트로 넘긴다. 연결이 안 될 때는 개발자 도구의 Network에서 요청 경로, 응답 상태, 응답 본문을 순서대로 확인한다. 404라면 경로가 맞는지, 응답이 HTML이라면 기대한 JSON을 받은 게 맞는지부터 확인한다.

**복습 순서:** 서버 메뉴가 한 번 뜨는지 → 메뉴를 검색해 카드가 줄어드는지 → 담은 뒤 새로고침해도 남는지 → 주문하면 비워지는지. 이 순서는 실행 확인용 체크리스트이며, 전부 테스트를 통과했다는 기록은 아니다.

같은 커밋의 `vite.config.ts`는 개발 중 `/api`로 시작하는 요청을 `http://localhost:8000`으로 전달하도록 설정했다. 경로를 바꾸는 규칙은 없으므로 파이썬 서버에는 `/api/menus.json` 요청이 도착한다. 커밋에서 프런트엔드 연결 설정을 확인했고, 파이썬 서버가 실제로 응답하는지는 실행해서 확인하지 않았다.

출처: [12월 9일 14:16 KST 커밋 · 파이썬 연결](https://github.com/murur/CH2_myNameCard/commit/e5d17939f9f658820325d1755276872ce7e1271a)

### 처음부터 다시 따라가기: 검색 → 담기 → 주문

#### STEP 1. 검색창에 ‘라떼’를 입력하면 어디부터 바뀔까?

1. 키를 누르면 검색창의 `onChange`가 실행된다. `e.target.value`는 방금 누른 한 글자가 아니라 입력칸에 있는 **전체 문자열**이다.
2. `setQuery(e.target.value)`가 검색어 상태를 바꾸면 React가 `App`을 다시 그린다. `value={query}` 때문에 입력칸도 같은 상태를 보여준다.
3. 다시 그리는 과정에서 `query.trim()`으로 앞뒤 공백을 빼고, 각 메뉴 이름을 `includes()`로 확인한다. 첫 커밋의 메뉴라면 ‘라떼’에 맞는 카페라떼와 바닐라라떼만 남는다.
4. `map()`은 남은 두 메뉴만 `MenuCard`로 만든다. `key={menu.id}`는 검색으로 카드 순서나 개수가 달라져도 React가 어느 메뉴 카드인지 알아보게 한다. 검색창에서 지운 것은 **검색어**지, 메뉴나 장바구니가 아니다.

#### STEP 2. 메뉴를 담은 뒤 새로고침하면 왜 사라지지 않을까?

1. 예를 들어 카페라떼 한 잔을 담으면 `cart`가 바뀐다. 합계는 바뀐 장바구니를 다시 순회해 계산한다.
2. React가 화면을 갱신한 뒤 `[cart]`를 보는 효과가 실행된다. 배열을 `JSON.stringify(cart)`로 문자열로 만들어 브라우저의 `kant-cart`에 넣는다. 화면에 보여줄 값은 `cart`, 새로고침 뒤에도 남길 사본은 `localStorage`라는 차이가 있다.
3. 새로고침하면 React 상태는 새로 시작한다. 이때 `useState(() => ...)`에 넘긴 초기화 함수가 저장된 문자열을 읽고 `JSON.parse()`로 복원한다. 저장된 값이 없으면 `[]`에서 시작한다.

#### STEP 3. ‘주문 확인’을 누르면 어떤 순서로 처리될까?

```ts
function submitOrder(e: SubmitEvent<HTMLFormElement>) {
  e.preventDefault();

  if (cart.length === 0) {
    alert("장바구니가 비었습니다.");
    return;
  }

  setCart([]);
  alert(`${customer}님 주문이 완료되었습니다`);
}
```

1. `<form onSubmit={submitOrder}>`가 폼 제출과 함수를 연결한다. `SubmitEvent<HTMLFormElement>`는 이 이벤트가 폼에서 발생한다는 타입이다.
2. 이름이 비어 있으면 브라우저의 `required` 검사에서 먼저 막힌다. 장바구니가 비면 버튼이 비활성화되고, 함수 안의 `if`도 빈 장바구니로 진행하는 것을 막는다. 여기서 `return`을 만나면 아래 두 줄까지 가지 않는다.
3. 조건을 통과하면 `setCart([])`로 장바구니를 비우도록 하고, 이름을 넣은 안내창을 띄운다. 바뀐 장바구니가 반영되면 합계는 0원이 되고 저장소에도 빈 배열이 기록된다. 이번 커밋은 여기까지이며, 주문 데이터를 서버에 보내는 작업은 들어 있지 않다.

#### STEP 4. 마지막 커밋에서는 왜 `useEffect`의 배열이 다를까?

- **장바구니 저장** **`[cart]`****:** 장바구니가 바뀔 때마다 저장해야 하므로 `cart`를 넣는다.
- **메뉴 요청** **`[]`****:** 컴포넌트가 마운트될 때 메뉴를 가져오고, 검색어나 장바구니가 바뀔 때마다 다시 요청할 필요는 없어서 빈 배열을 사용했다.
- 예를 들어 메뉴 요청 중에 ‘라떼’를 입력해도 새 요청을 보내지 않는다. 응답이 도착하면 `remoteMenus`가 바뀌고, 그때 이미 저장된 `query`로 받은 메뉴를 걸러낸다. 즉, **서버는 메뉴 데이터를 주고 검색은 React 화면에서 한다.**

#### STEP 5. 문제가 생기면 어느 단계부터 확인할까?

- **메뉴가 안 뜬다:** Network에서 `/api/menus.json` 요청 유무 → 상태 코드 → 응답이 JSON인지 확인한다. Vite는 경로를 바꾸지 않고 8000번 포트로 전달하므로, 서버에서도 `/api/menus.json` 경로가 맞아야 한다.
- **메뉴는 뜨는데 검색이 안 된다:** 입력값이 `query`에 들어가는지 → `remoteMenus`에 메뉴 데이터가 있는지 → 카드가 `filtered.map(...)`으로 그려지는지 차례로 확인한다.
- **새로고침하면 장바구니가 사라진다:** 개발자 도구에서 `kant-cart` 키가 저장됐는지, 그 값이 읽을 수 있는 JSON인지 확인한다. 현재 코드는 저장 실패를 잡지만, 복원할 JSON이 잘못된 경우는 따로 처리하지 않는다.

## 03. 검증 및 트러블슈팅

요청 URL·응답 상태·JSON 형식을 순서대로 확인한다. localStorage 파싱 및 저장된 데이터 형태도 구분한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] Cmd+Shift+N으로 VS Code 새 창을 열고 올바른 프로젝트 폴더에서 개발 서버를 실행한다.
- [ ] 검색어를 바꿔 filter 결과를 확인하고, 새로고침 후 장바구니가 남는지 확인한다.
- [ ] Python 서버와 Vite proxy의 요청 경로를 확인하고 로딩·오류 상태를 구분한다.
