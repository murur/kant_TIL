# 2026-12-23 TIL | OPICK 중복 주문 검증·관리자 목록·당류 목표

## 01. 학습 개요

- **학습일:** 2026-12-23
- **분류:** Projects/OPICK
- **핵심 키워드:** idempotency, transaction, LEFT JOIN, Server Action, sugar goal
- **한 줄 요약:** 중복·선택 주문을 검증하고 관리자 주문 목록·개인 당류 목표 및 주문 UI를 개선했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> 2026.12.23 · OPICK 팀 프로젝트 · 장바구니·주문 담당 김동현<br>GitHub PR 및 로컬 커밋을 기준으로 작성한 작업 복습 기록. 12/22 TIL 작성 이후 병합된 #82는 전날 보충 내용으로 구분했다. 오늘 확인한 기능과 이후 작업을 구분하여 기록한다.

### 1. 오늘 작업의 목표와 진행 순서

오늘은 중간 발표 일정에 맞춰 기존 주문 기능의 검증과 이슈 정리를 먼저 진행했다. 이후 주문 화면을 정리하고, 최종 발표에 필요한 관리자 주문 목록과 개인별 당류 목표를 구현했다.

| 순서 | 커밋 · 작업 | 결과 |
| --- | --- | --- |
| 1 | #76 완료 이슈 댓글, #38·#39 테스트 | 테스트 결과 기록 및 이슈 종료 |
| 2 | [f785754](https://github.com/Elysia0215/Opick/commit/f785754d2d0638a38c1cce0828d6274b80d2648c) · 주문 카드 디자인 및 요약 | 10:25 커밋, #88 11:08 main 병합 |
| 3 | [54a1895](https://github.com/Elysia0215/Opick/commit/54a1895) · 관리자 주문 목록·필터 | 15:00 커밋 |
| 4 | [d3a2651](https://github.com/Elysia0215/Opick/commit/d3a2651) · 개인 당류 목표 연동 | 15:01 커밋, #92 PR 등록 |

기록 시점 기준 로컬 feature/order에는 오늘 내 커밋 3개가 확인됐다. 작업 디렉터리는 변경 사항 없이 정리되어 있으며 원격 feature/order와 일치한다. #88은 병합 완료, #92는 아직 리뷰·병합 전이다. 팀원의 main 병합 커밋은 내 작업으로 계산하지 않았다.

### 2. 어제 최종 작업 보충: 브라우저 임시 주문에서 DB 주문으로

[12/22 TIL | OPICK 실제 메뉴 DB 연동과 주문 기능 PR 병합](2026-12-22_catalog-db-orders.md)을 작성한 뒤, 12/22 17:49에 [PR #82](https://github.com/Elysia0215/Opick/pull/82)가 병합됐다. 이 부분은 오늘 새로 작성한 커밋이 아니라 오늘 작업이 출발한 기준 코드다.

| 기능 | 이전 #76 | 12/22 최종 #82 |
| --- | --- | --- |
| 장바구니 저장 | 탭 단위 sessionStorage | 회원별 localStorage |
| 장바구니 수정 | 기존 항목 제거 후 주문 화면 이동 | 선택한 조합을 불러오고 다시 담을 때 교체 |
| 주문 완료 기록 | 브라우저 임시 데이터 | Supabase PostgreSQL orders 및 상세 테이블 |
| 결제 후 장바구니 | 선택된 조합 제거 | 저장 성공 확인 후 결제 수량만 차감 |
| 품절 | 메뉴 표시 중심 | 선택·주소 진입·서버 결제에서 방어 |
| 당류 | 공통 50g | 오늘 #92에서 회원별 목표로 발전 |

#### 2-1. 회원마다 장바구니 저장 공간 분리

`features/cart/preview-cart.ts`에서 회원 번호를 저장 키에 포함시켰다.

```ts
function cartStorageKey(memberId: number): string {
  return `cart_${memberId}`;
}
```

KANT CAFE 수업의 useCart.ts는 'kant-cart'라는 한 가지 키를 사용하고, useState로 읽은 목록을 useEffect에서 localStorage에 저장했다. OPICK에서는 같은 컴퓨터에서 다른 계정으로 로그인했을 때 장바구니가 섞이지 않게 회원 번호별로 키를 다르게 사용하는 방식으로 발전시켰다.

예를 들어 회원 10은 cart\_10, 회원 20은 cart\_20을 읽는다. 실제 사용자의 저장 키가 아니라 설명을 위한 예시다. localStorage는 브라우저에 저장되므로 다른 기기까지 동기화되는 기능은 아니다. 회원별 키 분리는 UI에서 목록을 분리하기 위한 것이며, 서버의 주문 권한 검사를 대신하지 않는다.

같은 탭에는 CustomEvent로 변경을 알리고 다른 탭에는 storage 이벤트를 사용한다. useCallback으로 회원 번호를 기준으로 구독 함수와 읽기 함수를 유지하며, useSyncExternalStore를 통해 화면에서 최신 값을 읽도록 했다. 컴포넌트가 사라지면 등록한 이벤트도 해제한다.

#### 2-2. 모의 결제 Server Action과 DB 저장

`app/checkout/actions.ts`의 submitMockOrder()에서 로그인 회원을 확인하고, 서버가 확인한 회원 번호와 주문서에서 전달한 번호가 같은지 검사한다. 이후 lib/orders.ts의 saveMockOrder()를 호출한다.

수업의 kant-blog에서 FormData로 제목·내용을 받아 INSERT한 것과 같은 서버 액션 원리를 사용했다. 하지만 주문은 한 행만 INSERT하고 끝나는 기능이 아니다. 주문 본문, 구성 상품, 맛, 토핑을 여러 테이블에 함께 기록해야 한다.

- orders: 주문번호, 회원, 주문자, 연락처, 전체 가격과 영양, 상태.
- order\_items: 주문에 포함된 상품의 사이즈·용기·단가·수량.
- order\_item\_flavors: 각 상품의 맛 선택.
- order\_item\_toppings: 각 상품의 토핑과 가격.

화면에서 전달한 금액을 그대로 신뢰하지 않고 현재 메뉴 DB를 다시 조회해 합계를 계산한다. 금액이 달라졌거나 판매 불가능한 상품이 있으면 저장하지 않고 다시 확인하도록 한다. 메뉴 이름과 가격이 나중에 변하더라도 주문 당시 내용을 확인할 수 있게 상세에 이름과 단가를 보관한다.

#### 2-3. 코드 보고 보충한 설명: 트랜잭션

아래는 lib/orders.ts의 저장 흐름을 복습용으로 단순화한 예시다.

```ts
const client = await pool.connect();
try {
  await client.query("BEGIN");
  // orders INSERT → order_id
  // order_items INSERT → order_item_id
  // 맛과 토핑 INSERT
  await client.query("COMMIT");
} catch (error) {
  await client.query("ROLLBACK");
  throw error;
} finally {
  client.release();
}
```

BEGIN은 여러 SQL을 하나의 작업 단위로 시작한다. 주문 본문은 저장됐는데 토핑 저장이 실패하는 경우, ROLLBACK으로 해당 트랜잭션의 변경을 되돌린다. 모두 성공하면 COMMIT하고 사용한 DB 연결을 반환한다. 실제 코드는 롤백 실패 시 연결 정리 오류도 처리한다.

INSERT ... RETURNING order\_id는 INSERT한 행의 ID를 즉시 돌려준다. 이 값을 상세 상품에 외래키로 전달할 수 있다. 이는 PostgreSQL 수업의 RETURNING을 주문과 상세 저장에 응용한 부분이다.

실제 코드는 unnest와 WITH ORDINALITY를 사용하여 맛 ID·이름 배열을 행으로 펼친다. 같은 맛을 두 칸 선택한 경우에도 배열에 남겨 두기 때문에 두 칸의 선택을 잃지 않는다. 품절 여부는 저장 도중 SELECT ... FOR SHARE로 재확인한다. 트랜잭션 중 행을 다른 작업이 임의로 바꾸는 상황을 줄이려는 방식이다. 이 부분은 강의에서 동일하게 다뤘는지 확인되지 않아 코드 기반 보충 학습으로 기록한다.

### 3. 오전: 중복 주문 방지 및 선택 주문 검증

#### 3-1. #38 중복 주문 방지

결제 버튼을 빠르게 두 번 누르면 서버에 여러 요청이 전달될 수 있다. 단순히 버튼의 스타일만 바꾸는 것으로는 주문 데이터의 중복 저장을 막기 어렵다.

```ts
const [paying, setPaying] = useState(false);
const submitting = useRef(false);

// 결제 함수 내부
if (completedPath || submitting.current) return;
submitting.current = true;
setPaying(true);
```

paying은 버튼을 disabled 상태로 만들고 '확인 중...' 문구를 표시하는 화면 상태다. submitting.current는 첫 요청 시작 시 즉시 true가 되어 React 화면이 다시 그려지기 전의 연속 클릭까지 막는 역할을 한다. finally에서 잠금을 해제해 실패 시 다시 시도할 수 있게 한다.

서버 쪽에서는 같은 주문 시도에 같은 attemptId를 사용한다. 요청 내용을 JSON.stringify로 비교해 동일하면 이전 ID를 재사용하고, 새로운 내용이면 crypto.randomUUID()로 새 ID를 만든다. 서버는 이를 주문 번호로 변환하여 중복 요청에 같은 주문 ID를 반환한다.

```sql
INSERT INTO public.orders (...)
VALUES (...)
ON CONFLICT (order_no) DO NOTHING
RETURNING order_id;
```

위 SQL은 핵심 구문만 발췌한 설명용 예시다. 주문번호의 고유 제약조건을 이용해 같은 번호를 가진 주문을 두 번 추가하지 않고, 기존 주문이 있으면 조회해서 반환한다. 버튼 잠금과 DB 중복 방지를 함께 사용하며, 이 패턴을 멱등성(같은 요청을 다시 보내도 같은 결과를 유지하는 방식)이라고 한다. 모든 새로고침이나 서로 다른 요청 ID까지 무조건 막는다는 의미는 아니다.

**오늘 테스트 기록:** 그린티 한 개 주문에서 결제 버튼을 빠르게 두 번 눌렀다. Supabase에 4,300원짜리 paid 주문 한 건만 저장된 것을 확인했다는 내용을 [#38 댓글](https://github.com/Elysia0215/Opick/issues/38#issuecomment-7975075917)에 남겼고 이슈를 닫았다.

#### 3-2. #39 선택된 장바구니 상품만 결제

전체 목록과 결제할 목록은 서로 다르다. 체크를 해제했다고 상품이 사라지면 안 되고, 결제가 성공한 항목만 목록에서 빼야 한다.

#82에서 개선된 `removePaidCartItems()`는 Map에 조합 키와 결제 수량을 저장한 뒤 기존 상품의 수량에서 차감한다.

```ts
const paidQuantities = new Map(
  paidItems.map((item) => [combinationKey(item), item.quantity]),
);

return items.flatMap((item) => {
  const quantity = item.quantity
    - (paidQuantities.get(combinationKey(item)) ?? 0);
  if (quantity <= 0) return [];
  return [quantity === item.quantity ? item : { ...item, quantity }];
});
```

Map은 키를 주면 해당 값(여기서는 결제 수량)을 찾을 수 있는 자료구조다. flatMap은 한 상품에서 \[\]를 반환하면 삭제하고, 배열에 상품 하나를 넣으면 유지한다. 예를 들어 결제 확인 중 동일 상품의 수량이 3개로 늘어났는데 2개를 결제했다면 1개가 남는다. 결제하지 않은 조합은 차감할 값이 없어 그대로 유지된다.

**오늘 테스트 기록:** 골드 메달 리본 + 그래놀라와 그린티를 담고 첫 번째 상품만 선택해 모의 결제를 진행했다. 선택 상품만 주문서와 Supabase에 저장되고 그린티는 장바구니에 남았다고 [#39 댓글](https://github.com/Elysia0215/Opick/issues/39#issuecomment-7974813846)에 기록했다. 이슈는 종료됐다.

실제 금전 결제가 아니라 모의 결제이며, 테스트 결과는 내가 GitHub에 남긴 기록을 기준으로 정리했다. 이 기록 작성 과정에서 새로운 주문을 추가로 생성하지는 않았다.

### 4. 주문 화면 디자인과 주문 요약 개선 (#88)

수정 파일은 app/order/size-picker.tsx, app/order/flavors/flavor-picker.tsx, app/order/toppings/topping-picker.tsx 세 개다.

#### 4-1. 카드 디자인 통일

사이즈, 용기, 맛, 토핑 선택 화면에 각각 달랐던 카드의 테두리, 모서리, 색상, 간격을 전체 메뉴와 비슷한 형태로 맞췄다. 선택한 카드에 aria-pressed로 상태를 표시하고 Tailwind 클래스로 선택 색상을 적용한다.

```ts
className="grid grid-cols-2 gap-3 sm:grid-cols-3 lg:grid-cols-4"
```

작은 화면은 2열, 넓은 화면은 3열 또는 4열로 바뀐다. 수업에서 실습한 CSS Grid와 Tailwind 반응형 클래스가 실제 주문 옵션에 사용된 예다. 버튼 선택 상태를 단지 색상으로만 보여 주지 않고 접근성 속성으로 표현한다.

#### 4-2. 기본 가격과 용기 추가금 구분

기존의 총 금액만 표시하면 어떤 옵션 때문에 가격이 올라가는지 알기 어려웠다. 주문 요약에서 사이즈 기본가, 용기 추가금, 최종 금액을 별도로 표시하도록 변경했다.

```ts
{size.price.toLocaleString("ko-KR")}원

{container && container.extraPrice > 0
  ? `+${container.extraPrice.toLocaleString("ko-KR")}원`
  : "추가금 없음"}
```

표시 원리를 설명한 예시 코드다. 실제 금액 계산은 기존 공통 계산 함수에서 가져온 결과를 사용한다. 예를 들어 사이즈 10,000원에 용기 500원이 추가되면 합계는 10,500원이다. 실제 DB 가격이 아닌 설명용 숫자다.

#### 4-3. 하프갤론 6개 선택 시 주문 요약 잘림 개선

맛이 많아질수록 오른쪽 '내 주문'의 목록이 길어진다. 기존 화면은 요약 제목과 하단 버튼을 보기 불편할 수 있었다.

```ts
<aside className="flex h-fit flex-col ... md:sticky md:top-32 md:max-h-[calc(100dvh-9rem)]">
  {/* 상단 제목 */}
  <div className="min-h-0 md:overflow-y-auto md:overscroll-contain">
    {/* 선택한 맛과 합계 */}
  </div>
  <div className="mt-2 shrink-0">
    {/* 이전 / 다음 단계 버튼 */}
  </div>
</aside>
```

복습용으로 구조를 간소화했다. sticky는 큰 화면에서 요약 영역이 스크롤과 함께 일정 위치에 머물게 한다. max-height로 화면 높이를 넘지 않도록 제한하고, 내부 상세만 스크롤되게 만든다. shrink-0은 제목·버튼이 Flex 배치에서 줄어들지 않도록 한다. min-h-0은 내부 영역이 필요한 만큼 줄어들어 overflow-y-auto가 작동하게 돕는다.

PR에 유료 용기 추가금, 토핑 선택·해제, 하프갤론 6칸의 주문 요약을 브라우저에서 확인했고 TypeScript 및 변경 파일 린트를 통과했다고 기록했다. [PR #88](https://github.com/Elysia0215/Opick/pull/88)은 main에 병합됐다.

### 5. 오후: 관리자 주문 목록과 상태별 필터 (#36 / #92)

#### 5-1. 관리자 메뉴와 페이지 생성

app/admin/layout.tsx 메뉴에 '/admin/orders'를 추가하고 app/admin/orders/page.tsx에서 주문 관리 화면을 구현했다. 주문 데이터를 조회하기 전에 await requireAdmin()을 호출한다. 메뉴를 숨기는 것만으로는 접근을 막을 수 없으므로 서버에서 관리자 권한을 확인해야 한다.

조회한 주문의 번호, 주문자 이름, 회원 이름, 총 금액, 상태를 표로 출력한다. 주문자가 가입 회원과 다를 수 있어 회원 이름과 주문자 이름을 별도로 표시한다.

#### 5-2. SQL LEFT JOIN과 주문 당시 이름

```sql
SELECT
  o.order_id,
  o.order_no,
  o.orderer_name,
  m.member_name,
  o.total_price,
  o.order_status
FROM public.orders AS o
LEFT JOIN public.members AS m
  ON m.member_id = o.member_id
WHERE ($1::text IS NULL OR o.order_status = $1)
ORDER BY o.created_at DESC, o.order_id DESC;
```

실제 PR에 추가된 SELECT문이다.

- AS o, AS m: 테이블 이름을 짧게 지정하는 별칭이다.
- LEFT JOIN: 왼쪽 orders의 행은 유지하고 연결 가능한 회원 이름을 붙인다. 회원 정보가 없다면 m.member\_name은 NULL이다.
- o.orderer\_name: 주문서를 작성할 때 입력한 이름이다. 가입 회원의 실제 이름과 다른 수령인 이름도 표시할 수 있다.
- WHERE: 전체 탭이라면 NULL을 전달해 모든 상태를 읽고, 선택 상태가 있다면 일치하는 주문만 가져온다.
- ORDER BY: 최신 주문부터 정렬하고 생성 시각이 동일하면 주문 ID를 기준으로 정렬한다.

SQL 수업의 JOIN과 WHERE를 응용한 부분이다. 비회원 주문을 향후 구현할 경우 그냥 INNER JOIN을 사용하면 회원과 연결되지 않는 주문이 목록에서 제외될 수 있다. LEFT JOIN은 이를 대비한 조회 구조다. 실제 비회원 주문 저장은 아직 구현 완료되지 않았다.

#### 5-3. URL을 통한 상태별 목록 필터

```ts
const { status } = await searchParams;
const selectedStatus =
  typeof status === "string"
    && statusTabs.some((tab) => tab.value === status)
    ? status : "";
```

관리자 화면은 /admin/orders?status=paid 등의 주소로 선택 상태를 전달한다. 허용된 탭 값인지 검사한 뒤 SQL 파라미터 \[selectedStatus \|\| null\]로 넘긴다. 문자열을 SQL에 직접 붙이지 않으므로 입력을 SQL 구조와 분리할 수 있다.

12/14 kant-blog 실습에서 await params로 게시글 ID를 읽었다. 이번에는 경로 자체의 ID가 아니라 주소 뒤의 검색 조건이므로 await searchParams를 사용한다.

```ts
const statusLabels: Record<string, string> = {
  paid: "주문완료",
  preparing: "준비중",
  ready: "픽업가능",
  done: "수령완료",
  canceled: "취소",
};
```

Record\<string, string>은 키, 값 모두 문자열인 객체 타입을 지정한다. Object.entries(statusLabels)는 \[key, value\] 형태의 배열을 만들고 map을 이용해 탭 데이터로 변환한다. 같은 상태 객체를 탭과 표의 한국어 라벨에 재사용할 수 있다.

아직 조회와 필터까지만 구현했다. 관리자 주문 상세, 상태 변경, 취소는 #36의 남은 기능이다. 팀원이 구현한 마이페이지 주문 취소([#86](https://github.com/Elysia0215/Opick/pull/86))는 paid 상태의 본인 주문만 취소하도록 되어 있다. 관리자 취소 정책은 팀 합의에 맞춰 별도로 정하고, 양쪽에서 갱신된 상태를 확인해야 한다.

### 6. 마이페이지 당류 목표를 주문 게이지로 연결 (#35 / #92)

#### 6-1. 공통 50g에서 개인 설정으로 변경

기존에는 공통 상수 50g을 이용해 모든 회원에게 같은 게이지를 보여 주었다. 오늘은 마이페이지에 저장한 회원의 sugar\_goal\_g 값을 로그인 정보에서 읽도록 변경했다.

```ts
const savedGoal = Number(user.sugar_goal_g);
return {
  member_id: user.member_id,
  sugarGoalG: Number.isSafeInteger(savedGoal) && savedGoal > 0
    ? savedGoal
    : DEFAULT_SUGAR_GOAL_G,
};
```

lib/order-auth.ts의 requireOrderUser()에서 회원 번호와 목표를 함께 반환한다. Number()로 숫자로 변환하고 양의 안전한 정수인지 확인한다. 값이 없거나 0 또는 잘못된 값이라면 기본값 50g으로 처리한다. 페이지 컴포넌트에서 sugarGoalG를 받아 FlavorPicker와 CartPreview에 prop으로 전달한다.

수업에서 부모 컴포넌트가 자식 카드에 메뉴와 이벤트 함수를 props로 전달한 것처럼, 이번에는 서버에서 읽은 개인 설정값을 자식 UI로 내려 보내는 방식이다.

#### 6-2. 목표 초과 표시

```ts
const sugarPercent = Math.min(
  (nutrition.sugar / sugarGoalG) * 100,
  100,
);
const isSugarOver = nutrition.sugar > sugarGoalG;
```

예를 들어 개인 목표가 45g일 때 선택한 맛의 당류가 36g이면 80%다. 54g이라면 실제 비율은 120%이지만 막대는 100%까지만 그린다. 화면 숫자는 실제 54g을 유지하고, 초과 여부에 따라 빨간색으로 표시한다.

장바구니에서는 체크한 상품들만 getCartSummary()에 전달하므로 선택 상품의 당류 합계가 계산에 반영된다.

```ts
<span className={isSugarOver ? "font-semibold text-red-600" : undefined}>
  {totalSugar.toFixed(1)}g / {sugarGoalG}g
  {isSugarOver && " · 목표 초과"}
</span>
<progress max={sugarGoalG} value={Math.min(totalSugar, sugarGoalG)} />
```

실제 코드의 초과 표시 부분을 간소화했다. progress가 나타내는 진행값은 목표를 넘지 않게 제한하고, 조건부 렌더링으로 초과 문구를 추가한다. 단일 맛의 '저당' 배지는 DB badge\_rules의 기준이며, 여러 맛과 수량을 더한 개인 목표 게이지와 다른 기준이다.

PR #92에 TypeScript 검사 통과 및 테스트 계정 목표를 45g으로 저장했을 때 맛 선택과 장바구니 양쪽에 반영된 결과를 기록했다. #35는 관련 PR에 Refs로 연결되어 있고 아직 GitHub 이슈는 열린 상태다.

### 7. 수업과 비교해서 복습한 내용

| 기존 수업·실습 | OPICK 적용 | 학습 포인트 |
| --- | --- | --- |
| KANT CAFE useState·useEffect·localStorage | 회원별 장바구니 | 키 분리, 탭 변경 이벤트, 회원별 props |
| 배열 map·filter·reduce, 객체 복사 | 선택 상품 합계와 결제 수량 차감 | Map, flatMap으로 기존 수량 보존 |
| kant-blog FormData, Server Action, SQL INSERT | 모의 결제 DB 저장 | 서버 검증, 다중 테이블 트랜잭션 |
| PostgreSQL JOIN, WHERE, RETURNING | 주문 상세 저장과 관리자 목록 | LEFT JOIN, 외래키, NULL 상태 필터 |
| Next.js await params, 페이지·Link | 관리자 상태별 목록 | searchParams로 필터 유지 |
| Tailwind Grid·Flex·조건부 클래스 | 카드, 고정 요약, 개인 당류 게이지 | 반응형 레이아웃과 동적 표시 |

위 수업 내용은 로컬 kant-cafe/src/hooks/useCart.ts, kant-blog/lib/posts.ts 및 kant-blog/app/posts/action.ts와 기존 학습 기록을 대조했다. 강의 영상 전체를 재확인한 것은 아니다.

**코드 보고 보충한 설명:** useRef로 즉시 잠금, 요청 ID를 재사용하는 멱등성, 트랜잭션, ON CONFLICT, unnest / WITH ORDINALITY, Map / flatMap, useSyncExternalStore와 storage 이벤트, Record 및 Object.entries, sticky와 내부 스크롤, 접근성 게이지 속성은 실제 프로젝트에서 확인한 응용 개념이다. 수업에서 아직 배우지 않았다고 단정하지 않고 다시 복습할 항목으로 남긴다.

### 8. GitHub 협업 및 이후 작업

- [#76 댓글](https://github.com/Elysia0215/Opick/pull/76#issuecomment-7974945822): #23 #24 #31 #32 #33 #34 #64 완료 범위를 기록하고 추가 수정은 #82로 안내했다.
- [#38](https://github.com/Elysia0215/Opick/issues/38), [#39](https://github.com/Elysia0215/Opick/issues/39): 테스트와 댓글 확인 후 종료.
- [#88](https://github.com/Elysia0215/Opick/pull/88): 디자인과 주문 요약 병합 완료.
- [#92](https://github.com/Elysia0215/Opick/pull/92): 관리자 주문 목록·필터, 당류 목표 연동 PR 등록. Refs #36, #35. 아직 병합 전이며 전체 기능 완료로 표시하지 않는다.
- 다음 작업: 2026-12-24까지 관리자 주문 상세·상태 변경·취소. 한 테스트 주문에서 주문완료 → 준비중 → 픽업가능 → 수령완료 흐름을 확인하고 별도의 주문에서 취소를 확인한다. 관리자 화면과 마이페이지에서 상태가 일치하는지 확인한 뒤 완료 이슈에 Closes를 사용한다.

팀 일정상 이후 회원 주문서 이름·연락처 자동 입력, 헤더 장바구니 개수, 개인 알레르기 주의, 맛 상세에서 첫 칸 미리 선택, 추천 메뉴 불러오기, 관리자 토핑 관리가 남아 있다. 비회원 주문은 필수 기능 완료 및 팀 DB 변경 협의 이후에만 도전한다.

#### 별도 확인 사항: 이미지·배포

아이스크림 이미지 다운로드 → 용량 최적화 → Supabase Storage 버킷 업로드 → DB URL 교체는 오늘 계획에 포함된 별도 작업이다. 완료 증거가 없으므로 구현 완료로 기록하지 않는다. 현재 main의 next.config.ts는 배스킨라빈스 도메인의 /upload/\*\*만 허용한다. Supabase Storage 주소로 바꾸려면 승인된 버킷 경로를 remotePatterns에 추가하고 실제 next/image 화면에 한 장을 테스트한 다음 일괄 변경해야 한다. 기존 DB URL과 상품 ID 매핑은 백업한다.

Supabase와 Vercel 연결 문제는 별도로 문의한 사항이다. 오류 로그와 장애 원인·해결을 확인할 수 없는 상태이므로 위 이미지 설정이 장애 원인이라고 단정하지 않는다.

### 9. 오늘 복습의 핵심

주문 화면의 디자인 뿐만 아니라 실제 DB 저장, 데이터의 중복 방지, 선택된 수량만 처리하는 로직이 중요한 이유를 다시 살펴보았다.

관리자 화면에서는 목록 조회 기능과 상태를 변경하는 기능이 별개라는 점을 구분했다. 회원 정보가 없더라도 주문이 조회되게 LEFT JOIN을 사용하고, 주문 당시 입력한 이름으로 수령인을 구분하도록 구현했다.

개인별 당류 설정을 기존 고정값 대신 로그인 회원의 DB 값과 연결하면서 여러 페이지가 같은 기준을 공유해야 한다는 점을 복습했다. 내일은 상태 변경과 취소까지 구현한 뒤 고객 화면과 관리자 화면 양쪽에서 데이터가 일치하는지 검증하는 것이 목표다.

#### 참고 자료

- [12/22 TIL | OPICK 실제 메뉴 DB 연동과 주문 기능 PR 병합](2026-12-22_catalog-db-orders.md) · [12/21 TIL | OPICK 장바구니 구현과 React·Next.js 수업 비교](2026-12-21_cart-implementation.md)
- [#82 주문 DB 저장과 회원별 장바구니](https://github.com/Elysia0215/Opick/pull/82)
- [#88 주문하기 카드 디자인과 주문 요약 개선](https://github.com/Elysia0215/Opick/pull/88)
- [#92 관리자 주문 목록 및 개인 당류 목표](https://github.com/Elysia0215/Opick/pull/92)
- [#36 관리자 주문 관리](https://github.com/Elysia0215/Opick/issues/36) · [#35 장바구니 당류](https://github.com/Elysia0215/Opick/issues/35)
- [팀 프로젝트 저장소](https://github.com/Elysia0215/Opick)

## 03. 검증 및 트러블슈팅

#38 테스트는 빠른 클릭 후 4,300원 모의 주문 한 건 저장, #39는 선택하지 않은 상품 유지 기록이다. #92는 당시 병합 전이었다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 고유 주문 번호와 ON CONFLICT의 역할을 버튼 잠금과 구분한다.
- [ ] 선택 결제 수량만 차감하는 Map/flatMap 흐름을 설명한다.
- [ ] 개인 당류 목표를 바꾸고 주문 목록 필터와 고객·관리자 상태를 확인한다.
