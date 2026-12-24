# 2026-12-21 TIL | 장바구니 구현과 수업 비교

- **학습일:** 2026-12-21
- **분류:** Projects/OPICK
- **핵심 요약:** KANT CAFE의 장바구니와 kant-blog의 서버 조회를 OPICK에 적용하고, 조합 비교·단계별 URL·탭 저장소 구독을 새로 학습했다.
- [전체 학습 목차](../../README.md)

---

> 2026.12.21 · 팀 프로젝트 OPICK · 로컬 작업 코드와 기존 수업 실습 비교

## 목차

1. 오늘 실제로 작업한 범위
2. 수업에서 배운 것과 달라진 점
3. 코드 보고 보충한 설명
4. 직접 검증한 결과와 아직 남은 작업

## 1. 오늘 실제로 작업한 범위

오늘은 사이즈·용기 → 맛 → 토핑을 고르는 화면에서 장바구니에 담고, 수량을 바꾸거나 삭제하는 흐름을 로컬에서 작업했다.<br>주문서와 주문 완료 화면도 **시연용 코드**로 연결했다. 실제 결제나 주문 DB 저장은 붙이지 않았다.<br>맛 목록은 서버에서 PostgreSQL을 조회하도록 작성했다. 사이즈·용기·토핑 가격과 옵션은 아직 샘플 값이다.<br>팀의 이번 발표 범위는 장바구니 담기와 화면까지다. 주문·주문 완료·토핑 화면은 로컬 실습 기록으로만 정리했다.

## 2. 수업에서 배운 것과 달라진 점

### 2-1. KANT CAFE의 메뉴 ID 비교 → OPICK의 커스텀 조합 비교

수업의 `useCart.ts`에서는 `item.menu.id === menu.id`로 이미 담은 메뉴인지 확인했다. `some()`으로 존재를 확인하고, `map()`으로 같은 항목만 새 객체로 교체해 수량을 올렸다. 합계는 `reduce()`로 가격 × 수량을 누적했다.<br>OPICK에서는 같은 아이스크림이어도 사이즈·용기·맛·토핑이 다르면 다른 줄이다. 그래서 `features/cart/cart.ts`에서 네 항목으로 조합 키를 만들고 `addToCart(items, selection)`에 기존 목록과 새 선택을 넘겼다.<br>같으면 기존 수량에 담은 수량을 더하고, 다르면 새 줄을 만든다. 수업에서 배운 반복문·객체 복사·배열 누적을 재사용했지만 비교 기준이 달라졌다. 이 함수는 화면이나 브라우저 저장소를 직접 호출하지 않기 때문에 따로 실행해서 확인할 수 있다.

### 2-2. React 상태와 브라우저 저장 → 여러 화면에서 같은 장바구니를 읽기

KANT CAFE는 `useState(loadCart)`로 시작하고, `useEffect`로 장바구니가 바뀔 때 `localStorage`에 JSON 문자열을 저장했다.<br>OPICK의 로컬 초안은 `preview-cart.ts`에서 탭 단위 `sessionStorage`를 읽고 쓰고, 장바구니·주문서가 이 저장소를 함께 바라본다. `useState`는 화면 오류나 선택 같은 각 화면의 상태에 계속 쓴다.<br>JSON으로 저장하고 다시 읽는 건 수업과 같다. 저장소를 여러 화면과 동기화하는 방식과 저장 범위가 달라졌다.

### 2-3. kant-blog의 서버 조회와 폼 → OPICK 메뉴 조회와 임시 주문

수업에서는 서버의 `pool.query()`로 PostgreSQL 게시글을 읽고, `await params`로 URL에 들어 있는 게시글 ID를 가져왔다. 폼에서는 `FormData`를 서버 액션으로 보내 처리했다.<br>OPICK도 서버에서 `pool.query()`로 판매 중인 맛을 가져오고, DB 컬럼명을 화면용 이름으로 바꿔 클라이언트 컴포넌트에 넘긴다. 완료 화면에서 `await params`로 주문 ID를 꺼내는 점도 비슷하다.<br>차이는 **주문을 어디에 남기느냐**다. 수업의 게시글은 DB에 저장됐지만, OPICK의 시연용 주문서는 `preventDefault()`와 `FormData`로 브라우저에서 입력을 읽고 같은 탭에 임시 완료 기록만 저장한다. DB에 읽기 쿼리가 있다는 사실과 주문이 DB에 저장된다는 것은 별개다.

## 3. 코드 보고 보충한 설명

아래는 확인한 수업 코드와 기존 TIL에서 같은 방식이 확인되지 않았거나, 이번에 처음 확인한 응용이다. 전체 강의 영상이나 모든 수업 자료를 대조한 것은 아니다.

### 3-1. 배열을 복사해서 정렬하고, 조합을 문자열로 비교하기

`[...flavorIds].sort((a, b) => a - b)`는 원본을 복사한 후 숫자 순서로 정렬한다. `sort()` 자체는 배열을 바꾸므로 복사 없이 쓰면 사용자가 고른 순서도 바뀐다. 비교 함수 없이 정렬하면 숫자도 문자열처럼 비교되어 12가 3보다 먼저 나올 수 있다.<br>정렬한 맛·토핑 목록과 사이즈·용기 ID를 `JSON.stringify()`로 묶는다. 수량을 키에서 빼야 1개 담은 줄과 2개를 더 담으려는 조합이 같은 줄로 인식된다.<br>`[12, 3]`과 `[3, 12]`는 같은 조합이다. 하지만 `[3, 3, 12]`와 `[3, 12, 12]`는 다른 조합이다. `Set`으로 중복을 지우면 둘 다 `[3, 12]`가 되므로, 맛을 몇 칸 골랐는지까지 남겨야 하는 여기에는 맞지 않는다.

### 3-2. `URLSearchParams.append()`와 `searchParams`

사이즈 화면에서 다음 단계로 넘어갈 때는 선택 ID를 주소에 담는다. 예: `?sizeId=2&containerId=10&flavorId=3&flavorId=3`.<br>`append()`는 같은 이름으로 값을 여러 개 붙인다. 여기서 `set()`을 반복하면 같은 이름의 이전 값이 덮여 바닐라를 두 칸 담은 정보가 사라진다.<br>서버 페이지에서는 `await searchParams`로 이 값을 읽는다. `params`가 `/orders/[id]/complete`의 경로 일부라면, `searchParams`는 주소의 `?` 뒤에 붙는 선택값이다.<br>`readOrderSelection()`은 ID가 메뉴에 있는지, 콘·컵에 용기가 있는지, 맛이 허용된 칸 수를 넘지 않았는지 검사한다. 토핑 화면에서는 맛 칸이 덜 채워졌으면 맛 선택으로 돌려보낸다. [URLSearchParams.append() 문서](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/append)

### 3-3. `sessionStorage`, 커스텀 이벤트, `useSyncExternalStore`

`sessionStorage`는 같은 탭에서 새로고침해도 유지되지만 탭 세션이 끝나면 사라지는 저장소다. 이번 파일은 고정 키 `opick-preview-cart`를 사용하므로 **회원별** **`localStorage`****라는 팀 요구사항과는 아직 다르다.** 저장 API는 브라우저에서만 읽도록 분리했다.<br>`useSyncExternalStore(구독 함수, 현재 값 읽기, 서버에서 사용할 값)`는 React 바깥의 값이 바뀌었을 때 다시 읽게 해 주는 훅이다. 저장 직후 `dispatchEvent()`로 같은 탭에 “장바구니가 바뀌었다”고 알리고, 구독을 끝내면 `removeEventListener()`로 등록을 지운다.<br>현재 값은 매번 새 배열로 만들어 반환하지 않고 저장된 **JSON 문자열**로 반환한다. 변경되지 않은 값이 같은 값으로 인식되도록 하기 위해서다. 서버에서는 브라우저가 없으므로 `undefined`를 반환해 초기 로딩과 빈 장바구니 `"[]"`를 구분한다. [React 공식 문서](https://react.dev/reference/react/useSyncExternalStore) · [브라우저 저장소 문서](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage)

### 3-4. 서버 SQL에서 재료·알레르기를 배열로 읽기

`lib/order-flavors.ts`는 수업에서 배운 `pool.query()`와 `$1, $2`를 재사용한다. 추가로 `ARRAY(SELECT DISTINCT …)`를 써서 맛 하나의 원물과 알레르기를 각각 배열로 가져온다. 예를 들어 맛 하나에 원물이 2개, 알레르기가 3개여도 화면에는 맛 카드 한 장과 세부 배열 두 개를 넘긴다.<br>`::double precision`은 당류·단백질 등 지정한 SQL 값을 부동소수점 타입으로 변환한다. 조회 결과는 `flavor_id` → `id`, `sugar_g` → `nutrition.sugar`처럼 화면에서 쓰는 모양으로 바꾼다. `server-only`로 DB 접근 코드를 클라이언트에 직접 가져오지 않도록 한다. [PostgreSQL 표현식 문서](https://www.postgresql.org/docs/current/sql-expressions.html)

### 3-5. 가격·영양값과 화면에서 보충한 문법

표시용 합계는 한 조합의 사이즈·용기·토핑 금액을 구하고 수량을 곱한다. 맛의 영양값은 코드상 115g 기준이므로, `사이즈 중량 ÷ 맛 칸 수 ÷ 115` 비율을 각 맛에 곱한다. 토핑은 한 개 분량 값을 그대로 더한다. `keyof Nutrition`은 영양 항목 이름을 타입의 키로 제한해, 반복문에서 칼로리·당류 등을 같은 방식으로 계산한다.<br>맛 상세 팝업에는 `useRef`로 실제 `<dialog>`를 잡고 `showModal()`로 여는 방식이 쓰였다. 여기서 `useEffect`는 이미 수업에서 사용한 훅이고, DOM 요소를 참조해 브라우저 메서드를 호출하는 것이 이번 응용이다.<br>임시 주문은 `crypto.randomUUID()`로 완료 화면 주소에 쓸 ID를 만들고, 연락처는 정상 형식인지 확인한 뒤 마지막 네 자리만 임시 기록에 남긴다. 완료 정보를 남긴 다음 장바구니를 비우며, 비우기에 실패하면 방금 남긴 기록을 지우도록 한 코드다. 이는 브라우저에서 실패를 보완하는 처리이지, PostgreSQL 트랜잭션이나 실제 결제가 아니다.

## 4. 직접 검증한 결과와 아직 남은 작업

- **실행으로 확인:** 동일 조합의 맛·토핑 순서를 바꿔도 한 줄에 합쳐지고 수량이 3이 됐다. 토핑 구성이 다르면 두 줄이 됐다. 정렬 후에도 원본 배열은 유지됐고, 중복 맛 구성이 다른 조합은 다른 키가 됐다. 소수 수량은 담지 않았다.
- **실행으로 확인:** 같은 맛 두 칸은 URL을 거쳐도 유지됐다. 콘·컵에 용기가 빠진 입력은 거절됐다. 샘플 더블에 바닐라 두 칸과 그래놀라를 넣은 예는 5,000원, 당류 44g으로 계산됐다. 프로젝트 TypeScript 검사도 통과했다.
- **아직 확인하지 않음:** 실제 브라우저 클릭·새로고침, PostgreSQL 조회 실행, 상품 상세 버튼 연동, PR·배포. 임시 주문 기록은 실제 주문으로 집계되지 않는다.
- **다음:** 첫 PR에는 `addToCart()`와 필요한 타입·조합 키만 포함한다. 이후 회원 ID별 저장 키를 적용한 뒤, 같은 조합 두 번 담기 → 새로고침 → 수량 변경·삭제 → 다른 회원으로 전환했을 때 장바구니가 섞이지 않는지 확인한다.

## 비교에 사용한 수업 기록

- [12/10 TIL | React 커스텀 훅으로 장바구니 분리](../../Frontend/React/2026-12-10_custom-hooks-context.md)
- [12/14 TIL | Next.js 블로그 라우팅과 로딩 화면](../../Frontend/Next.js/2026-12-14_app-router-routing.md)
- [12/15 TIL | Next.js 글 작성 폼과 PostgreSQL 연결 확인](../../Frontend/Next.js/2026-12-15_server-actions-postgresql.md) · [12/16 TIL | Next.js 게시글 조회·작성·수정·삭제](../../Frontend/Next.js/2026-12-16_postgresql-crud.md)
- [OPICK #31 장바구니 담기](https://github.com/Elysia0215/Opick/issues/31) · [#32 장바구니 화면](https://github.com/Elysia0215/Opick/issues/32)
