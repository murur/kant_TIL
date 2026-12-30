# 2026-12-22 TIL | OPICK 메뉴 DB 연동·선택 주문·PR

## 01. 학습 개요

- **학습일:** 2026-12-22
- **분류:** Projects/OPICK
- **핵심 키워드:** Supabase, SQL, cart, 선택 결제, Server Action, PR #76
- **한 줄 요약:** 샘플 메뉴 옵션을 DB 조회로 전환하고 선택 상품 합계·모의 결제를 연동하여 PR을 병합했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> 2026.12.22 · OPICK 팀 프로젝트 · [PR #76](https://github.com/Elysia0215/Opick/pull/76) 기준<br>전날 로컬 코드와의 차이를 중심으로 작성. 오늘 PR에는 TypeScript 검사 및 비로그인 리다이렉트 확인이 기록되어 있으며, 로그인 후 전체 주문 흐름은 검증이 남아 있다.

### 상세 학습 순서

1. 오늘 작업에서 달라진 점
2. Supabase 메뉴 연결
3. 선택 상품만 주문하는 흐름
4. 공통 메뉴 조회·검색 필터와 로그인 검증
5. 코드 보고 보충한 설명
6. GitHub 협업과 검증 결과

### 1. 오늘 작업에서 달라진 점

| 구분 | 12/21 로컬 초안 | 12/22 PR #76 |
| --- | --- | --- |
| 메뉴 데이터 | 맛은 DB 조회, 사이즈·용기·토핑은 샘플 배열 | 사이즈·용기·맛·활성 토핑을 DB에서 가져오는 코드로 변경 |
| 장바구니 | 전체 목록과 합계 | 체크박스로 일부 상품 선택, 선택한 상품의 합계 계산 |
| 모의 주문 | 전체 장바구니 비우기 | 선택·결제한 조합만 제거 |
| 공통 기능 | 주문용 맛 조회 중심 | 전체 메뉴와 주문하기가 공통 조회·필터 사용 |
| 로그인 | 로컬 미리보기 중심 | 서버에서 로그인 확인 후 페이지 렌더링 |
| GitHub | 로컬 코드 | 오후 3:36 main 병합 |

완성된 기능처럼 보이는 화면도 실제 주문 DB에 저장되는 것과는 다르다. 이번 PR은 모의 결제와 브라우저 임시 주문 완료 기록을 포함하며 실제 결제나 주문 테이블 INSERT는 구현하지 않았다.

### 2. Supabase 메뉴 연결

#### 2-1. 사이즈·용기·토핑 샘플을 실제 테이블로 바꾸기

`lib/order-catalog.ts`에 주문 옵션을 가져오는 서버 함수를 분리했다.

- `getSizeAndContainerOptions()`: sizes, containers 테이블에서 사이즈, 맛 칸 수, 전체 중량, 가격, 용기 추가금을 가져온다.
- `getOrderMenu()`: 위 옵션과 판매 중인 맛 목록을 합친다.
- `getOrderCatalog()`: 주문 메뉴에 현재 활성화된 토핑을 추가한다.

수업의 kant-blog에서 작성한 `pool.query()`는 게시글을 조회했다. 이번에는 여러 테이블을 조회한 후 아래처럼 DB 컬럼과 화면의 타입을 맞춘다는 차이가 있다.

```ts
return {
  id: row.size_id,
  name: row.size_name,
  kind: row.weight_basis === "cone_cup" ? "cup-cone" : "hand-pack",
  flavorCount: row.flavor_count,
  weightG: row.weight_g,
  price: row.price,
};
```

이렇게 하면 UI는 DB의 `size_name` 대신 화면용 `name`을 공통으로 사용할 수 있다. DB에서 읽은 사이즈의 맛 칸 수와 중량을 실제 선택·영양 계산에 사용한다. 토핑이 등록되지 않았을 때는 빈 배열이므로 토핑 없이 선택할 수 있다.

#### 2-2. 장바구니 ID를 현재 메뉴와 연결하기

`features/cart/cart-summary.ts`의 `getCartSummary(items, catalog)`가 장바구니에 저장된 사이즈·용기·맛·토핑 ID를 DB에서 받은 메뉴와 비교한다.<br>같은 계산 함수를 장바구니 화면과 주문서가 같이 사용하기 때문에, 같은 목록을 넘겼을 때 화면별로 다른 합계식을 만들 필요가 없다.<br>예를 들어 한 조합이 5,000원이고 수량이 2라면 해당 줄 금액은 10,000원이다. 다른 조합이 3,000원이라면 총 13,000원이지만 두 번째 상품만 선택할 경우 선택 합계는 3,000원이 된다. 예시 금액이며 실제 DB 가격은 아니다.

판매 종료로 인해 이름이나 영양값을 찾을 수 없으면 줄의 `totals`는 `null`이 되고, `hasUnavailableItem`을 통해 주문 진행을 막는다. 가격을 0원으로 처리해서 그대로 결제하는 것을 방지하려는 구조다.

### 3. 선택 상품만 주문하는 흐름

#### 3-1. 체크박스 상태와 선택 합계

장바구니 화면은 전체 목록 자체를 바꾸지 않고, 체크를 해제한 상품의 조합 키를 `uncheckedKeys`라는 React 상태에 보관한다.

```ts
const selectedItems = items.filter(
  (item) => !uncheckedKeys.includes(combinationKey(item)),
);
const { totalPrice, totalSugar, hasUnavailableItem } =
  getCartSummary(selectedItems, catalog);
```

수업에서 메뉴 검색 시 `filter()`를 사용했던 것과 같은 원리다. 다만 이번에는 검색 결과 대신 주문할 상품만 남긴다. 목록에서 체크를 해제해도 데이터 자체는 지워지지 않는다. 체크 상태를 바꾸면 선택 합계와 당류 합계가 함께 계산된다.

#### 3-2. 주문서로 선택값 전달

장바구니에서 선택한 각 조합 키를 URL의 `item` 파라미터로 전달한다.<br>`app/checkout/page.tsx`는 `await searchParams`로 읽고, 한 개이면 배열로 감싸고 여러 개이면 배열 그대로 전달한다.<br>주문서에서는 선택 키를 `Set`으로 만들어 `has()`로 각 장바구니 상품이 포함되어 있는지 확인한다.<br>12/21에는 맛 배열을 정렬해서 중복 맛의 개수를 유지해야 했으므로 Set으로 맛의 중복을 제거하면 안 됐다. 오늘 Set을 사용하는 대상은 이미 만들어진 **상품 조합 키 목록**이다. 각각의 맛까지 집합으로 바꾸는 것과는 다르다.

#### 3-3. 모의 결제 뒤 선택한 상품만 제거

`completePreviewOrder()`는 버튼을 누르는 순간 브라우저 저장소를 다시 읽고 실제 선택한 항목만 필터링한다. 이름 및 연락처와 빈 주문·사용 불가능 상품 여부를 검사한 뒤, 먼저 임시 완료 정보를 저장하고 결제 대상만 제거한다.

```ts
const paidKeys = new Set(
  rows.map(({ item }) => combinationKey(item)),
);
updatePreviewCart((current) =>
  current.filter((item) => !paidKeys.has(combinationKey(item))),
);
```

A와 B가 담겨 있고 A만 선택했다면 모의 주문에는 A만 기록되고 B는 장바구니에 남는 것이 코드상 기대 결과다.<br>임시 완료 기록을 생성한 뒤 장바구니 갱신에 실패하면 해당 완료 기록을 삭제한다. 이는 브라우저의 실패 보완 처리이며 DB 트랜잭션이나 실제 결제 취소 처리가 아니다.

### 4. 공통 메뉴 조회·검색 필터와 로그인 검증

#### 4-1. 메뉴 조회를 하나로 공유하기

`lib/flavor-catalog.ts`의 `getFlavorCatalog(view)`를 만들고 전체 메뉴와 주문하기가 호출하도록 했다.<br>전체 메뉴에서는 숨김 상태를 제외하고, 주문하기에서는 판매 중이면서 115g 기준인 맛만 선택한다. 원물·알레르기 데이터는 배열로 함께 조회한다.<br>`COALESCE(f.image_url, '')`는 DB 이미지 주소가 NULL일 때 빈 문자열을 사용한다. `ORDER BY release_order DESC, flavor_id`는 출시 순서와 ID를 정렬 기준으로 사용한다.

`features/flavors/flavor-filters.ts`는 이름·원물 검색, 카테고리, 알레르기 제외, 코드에 정한 저당·고단백 필터 기준을 한 곳에서 관리한다. 전체 메뉴와 주문 화면의 표시 데이터 타입은 다르더라도 필요한 필드만 같은 모양으로 바꾸어 필터를 공유한다.

#### 4-2. 로그인하지 않은 사용자 처리

`lib/order-auth.ts`에 서버 전용 `requireOrderUser()`를 추가했다.

```ts
export async function requireOrderUser() {
  if (!(await getCurrentUser())) {
    redirect("/login");
  }
}
```

각 페이지에서 메뉴를 읽기 전에 이 함수를 호출한다. 팀원의 공통 로그인 회원 조회 함수를 다시 구현하지 않고 사용했다. 화면에서 주문 버튼을 감추는 것과 서버에서 접근을 확인하는 것은 다르다.<br>다만 로그인 확인을 붙였다는 사실이 장바구니가 회원별로 분리되었다는 뜻은 아니다. 현재 장바구니 저장 키는 여전히 탭 단위 공통 sessionStorage 키다.

### 5. 코드 보고 보충한 설명

기존 수업에서 확인한 `async/await`, 배열 map/filter/reduce, 서버 컴포넌트, pool.query(), redirect를 재사용했다. 다음은 수업에서 이미 다뤘는지 확인되지 않았거나 오늘 새롭게 응용한 부분이다.

#### 5-1. Promise.all() — 독립된 비동기 조회를 함께 실행

```ts
const [sizes, containers] = await Promise.all([
  pool.query<SizeRow>("..."),
  pool.query<ContainerRow>("..."),
]);
```

일반적인 `await`를 두 줄 연속 사용하면 첫 조회의 결과를 기다린 다음 두 번째 조회를 시작한다. `Promise.all()`은 서로 독립인 요청을 같은 단계에서 시작해 둘 다 완료되면 결과를 받아온다. 반환 순서는 입력 순서다. 한 요청이라도 실패하면 전체 await가 실패한다. 여기서는 사이즈와 용기 조회가 서로의 결과를 필요로 하지 않아 함께 호출할 수 있다. [MDN Promise.all](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)

#### 5-2. connection()과 조회 시점

`await connection()`은 실제 요청이 들어올 때 실행하는 동적 렌더링을 요청하기 위한 Next.js 함수다. 이번 코드는 사이즈와 용기를 빌드 시점에 고정하는 대신 요청 시 메뉴를 조회하도록 구성했다. 이는 PostgreSQL 연결을 생성하는 `pool`과 다른 역할이다. [Next.js connection 문서](https://nextjs.org/docs/app/api-reference/functions/connection)

#### 5-3. 제네릭 \<T>와 공통 필터

`filterFlavors<T>(flavors, options, getFields)`에서 T는 호출할 때 전달하는 원래 상품 타입이다. `getFields(flavor)`로 비교할 공통 필드만 꺼내고 결과는 원래 T 배열을 반환한다. 예를 들어 메뉴의 `flavor_name`과 주문 화면의 `name`이 달라도 비교에 필요한 이름 형태만 맞추면 같은 필터를 쓸 수 있다. 수업의 일반 배열 필터에서 타입까지 재사용 가능하게 확장한 방식이다. [TypeScript 제네릭 문서](https://www.typescriptlang.org/docs/handbook/2/generics.html)

#### 5-4. 체크박스 indeterminate와 외부 이미지 설정

전체 선택 체크박스는 모두 선택이면 checked, 일부 선택이면 DOM의 `indeterminate` 속성을 켠다. 이는 선택이 일부라는 표시를 주는 것으로, 실제 선택 목록의 값은 별도로 관리해야 한다. [MDN indeterminate](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/indeterminate)<br>Next.js의 `next.config.ts`에는 맛 사진에 사용할 원격 도메인과 경로를 제한한 `images.remotePatterns` 설정이 추가됐다. 모든 외부 이미지를 허용하는 대신 정해진 출처의 이미지 경로만 허용하도록 했다.

### 6. GitHub 협업과 검증 결과

- [PR #76](https://github.com/Elysia0215/Opick/pull/76): 주문 작업 파일 26개, TypeScript 검사·비로그인 리다이렉트 확인이 PR에 기록됨. 12/22 15:36 KST main 병합 완료. 관련 이슈 #31, #32, #33, #34, #64는 Refs로 연결했고, 병합 자체와 이슈 완료는 구분한다.
- [PR #78](https://github.com/Elysia0215/Opick/pull/78)에서 팀원이 공통 메뉴 조회·필터를 이어서 사용했다. 내가 만든 기능을 다른 사람이 재사용할 수 있도록 분리하는 팀 개발의 중요성을 배웠다.
- 남은 확인 사항: 로그인 후 실제 배포 화면에서 같은 조합 담기, 새로고침 후 목록 유지, 일부 선택, 수량과 합계 변경 및 선택 상품만 모의 주문까지 전체 브라우저 흐름 확인.
- `수정` 버튼은 현재 해당 항목을 지운 뒤 빈 주문 첫 화면으로 이동한다. 기존 선택값을 미리 채우는 기능이 구현됐다고 보면 안 된다.
- 회원별 localStorage, 실제 주문 DB 저장, 중복 주문 방지의 서버 검증은 별도 작업이다. 이번 발표에서는 팀이 합의한 장바구니 시연 범위를 기준으로 한다.

### 참고 자료

- [12/21 TIL | OPICK 장바구니 구현과 React·Next.js 수업 비교](2026-12-21_cart-implementation.md)
- [오늘 PR #76](https://github.com/Elysia0215/Opick/pull/76) · [장바구니 화면 #32](https://github.com/Elysia0215/Opick/issues/32) · [메뉴 통합 PR #78](https://github.com/Elysia0215/Opick/pull/78)
- [팀 배포 URL](https://opick-liard.vercel.app) (로그인 후 전체 시연 직접 확인은 아직 하지 않음)

## 03. 검증 및 트러블슈팅

#76 당시 타입 검사와 비로그인 리다이렉트 확인이 기록되었고 로그인 후 전체 흐름의 브라우저 검증은 남아 있었다. 실제 금전 결제가 아니다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 현재 DB 메뉴 ID를 기존 장바구니와 매칭해 가격·성분 합계를 계산한다.
- [ ] 체크한 상품만 주문하고 체크하지 않은 상품은 남는지 확인한다.
- [ ] 비로그인 접근과 품절·가격 변경 시 서버 검증 흐름을 설명한다.
