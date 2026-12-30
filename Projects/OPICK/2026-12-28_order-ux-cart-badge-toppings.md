# 2026-12-28 TIL | OPICK 주문 UX·추천 연동·장바구니 배지·토핑 관리

## 01. 학습 개요

- **학습일:** 2026-12-28
- **분류:** Projects/OPICK
- **핵심 키워드:** OrderSteps, 추천 조합, CartCountBadge, xmin, BroadcastChannel
- **한 줄 요약:** 주문 단계·추천 연동·알레르기 필터, 장바구니 배지와 관리자 토핑 변경 검사를 구현했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> 2026.12.28 · OPICK 팀 프로젝트 · 장바구니·주문 담당
>
> 12/24 이후 main과 내 작업 브랜치의 변경사항을 합친 뒤 작성한 실제 커밋 및 PR 기준 학습 기록. 팀원의 기능은 연동 대상으로 구분했다.

### 1. 작업 목표와 커밋

| 한국 시간 | 작업 |
| --- | --- |
| 13:50, 13:53 | main 변경사항을 feature/order에 병합 |
| 16:49 | 최신 main 재병합 |
| 16:51 | [49c9b14](https://github.com/Elysia0215/Opick/commit/49c9b144a8afb2ec3131bad95685668ea4fb59f7) 주문 단계·장바구니 배지·관리자 토핑 관리 |
| 17:22 | [PR #109](https://github.com/Elysia0215/Opick/pull/109) main 병합 |

이 커밋에는 23개 파일의 변경(730줄 추가, 168줄 삭제)이 포함됐다. 병합 커밋은 팀원의 코드를 받아 온 기록이고, 직접 구현한 내용은 위 기능 커밋을 기준으로 정리한다.

지난 작업에서 장바구니와 모의 결제, 관리자 주문 상세·상태 변경의 큰 흐름을 만들었다. 오늘은 고객이 주문을 더 쉽게 진행할 수 있도록 화면과 추천 기능을 연결하고, 매장의 토핑 설정이 고객 화면과 결제 검증에 이어지도록 보완했다.

### 2. 주문 단계를 공통 컴포넌트로 분리

주문은 사이즈·용기 → 맛 → 토핑 순서로 진행한다. 페이지마다 현재 단계를 별도의 HTML로 작성하던 것을 OrderSteps.tsx로 통합했다.

```tsx
const steps = ["사이즈·용기", "맛", "토핑"];
export default function OrderSteps({ current }: { current: 1 | 2 | 3 }) {
  return (
    <ol aria-label="주문 단계">
      {steps.map((label, index) => {
        const number = index + 1;
        const active = number === current;
        const completed = number < current;
        return (
          <li key={label} aria-current={active ? "step" : undefined}>
            {completed ? "✓" : number} {label}
          </li>
        );
      })}
    </ol>
  );
}
```

실제 JSX에서 스타일을 생략한 복습용 예시다. 단계별 페이지는 OrderSteps에 current={1}, {2}, {3}만 전달한다. 완료한 단계는 체크로, 현재 단계는 강조, 아직 오지 않은 단계는 회색으로 처리한다. aria-current="step"은 스크린리더가 현재 단계를 인식하는 데 도움을 준다.

TypeScript의 1 | 2 | 3은 셋 중 한 값만 전달할 수 있다는 리터럴 유니온 타입이다. React 수업에서 props와 컴포넌트 재사용을 배웠던 원리를 적용한 것이다.

### 3. 추천 메뉴와 맛 상세에서 주문으로 연결

#### 3-1. 추천 메뉴 DB 조회

팀원이 구현한 추천 메뉴 데이터를 주문 첫 단계에서도 사용할 수 있도록 연결했다. 추천 메뉴 전체를 따로 새로 만든 것이 아니라 이미 존재하는 recommended_menus와 recommended_menu_flavors, flavors 테이블을 사용한다.

```sql
SELECT m.recommended_menu_id AS id,
       m.recommended_menu_name AS name,
       m.size_id AS "sizeId",
       m.container_id AS "containerId",
       bool_or(f.flavor_status = 'sold_out') AS "isSoldOut",
       json_agg(
         json_build_object('id', f.flavor_id,
           'name', f.flavor_name, 'image', f.image_url)
         ORDER BY link.recommended_menu_flavor_id
       ) AS flavors
FROM public.recommended_menus AS m
JOIN public.recommended_menu_flavors AS link
  ON link.recommended_menu_id = m.recommended_menu_id
LEFT JOIN public.flavors AS f ON f.flavor_id = link.flavor_id
WHERE m.is_active = true
GROUP BY m.recommended_menu_id
HAVING COUNT(*) = COUNT(*) FILTER (
  WHERE f.flavor_status IN ('on_sale', 'sold_out')
    AND f.serving_size_g = 115
)
ORDER BY m.sort_order, m.recommended_menu_id
```

bool_or는 묶음 안에 하나라도 true가 있는지 구한다. 추천 조합에 품절 맛이 하나라도 있으면 isSoldOut을 true로 만들어 버튼을 비활성화한다.

json_build_object는 각각의 맛을 id/name/image 객체로 만들고, json_agg는 객체들을 배열로 묶는다. ORDER BY를 집계 안에 두어 추천 조합의 선택 순서를 유지한다.

HAVING은 GROUP BY로 묶은 뒤 원하는 조건을 검사한다. 모든 맛이 판매 중 또는 품절인 115g 단위인지 비교해 숨겨졌거나 유효하지 않은 맛이 들어 있는 조합은 제외한다.

```ts
const [options, menus, initialSelection] = await Promise.all([
  getSizeAndContainerOptions(),
  getRecommendations(),
  searchParams,
]);
const recommendations = menus.filter((menu) => {
  const size = options.sizes.find((option) => option.id === menu.sizeId);
  return size && menu.flavors.length === size.flavorCount;
}).slice(0, 3);
```

조회 결과에서 실제 사이즈와 맛 칸 수가 일치하는 조합만 순서대로 최대 3개 표시한다. 독립 조회를 Promise.all로 함께 실행하지만 DB 연결 수를 늘려도 된다는 의미는 아니다.

#### 3-2. 기존 주문 주소를 재사용

추천에서 별도의 장바구니 구조를 만들지 않고 makeOrderQuery로 사이즈, 용기, 맛 ID를 전달한다. 컵·콘 사이즈인데 올바른 용기가 없다면 pendingMenu에 조합을 기억한 뒤 사용자가 용기를 선택하게 한다. 핸드팩은 용기 ID를 비운다.

```ts
const fromFlavorPage = initialSelection.sizeId === undefined &&
  typeof initialSelection.flavorId === "string";
let flavorIds: number[] = [];
if (pendingMenu) {
  flavorIds = pendingMenu.flavors.map((flavor) => flavor.id);
} else if (fromFlavorPage || selectedSize.id === initialSize?.id) {
  flavorIds = [initialSelection.flavorId ?? []].flat()
    .map(Number)
    .filter((id) => Number.isSafeInteger(id) && id > 0)
    .slice(0, selectedSize.flavorCount);
}
```

전체 메뉴의 맛 상세에서 /order?flavorId=번호로 이동하면 처음에는 사이즈 정보가 없다. 이전 코드에서는 사이즈가 같을 때만 맛을 보존했기 때문에 상세에서 온 맛 ID가 없어질 수 있었다. 이번에는 사이즈를 새로 골라도 상세에서 전달한 맛을 첫 칸에 유지하도록 했다. 추천 조합을 선택한 경우는 추천 맛 배열을 우선한다. 동일한 맛을 여러 칸 골라도 배열의 순서와 개수를 보존한다.

### 4. 맛 선택 화면의 필터 및 당류 표시

#### 4-1. 필터는 기존 수업의 배열 검색을 확장

검색어, 맛 분류, 저당, 고단백, 품절 제외, 개인 알레르기 및 직접 선택한 알레르기를 조합했다.

```ts
const excludedAllergens = excludeMemberAllergens
  ? [...memberAllergens, ...excluded]
  : excluded;
```

마이페이지에 저장한 내 알레르기와 이번 주문 화면에서 추가로 선택한 성분을 합친다. 화면에서 선택을 해제해도 가입 정보 자체는 수정하지 않는다. 마이페이지 값과 일회성 화면 상태를 구분한 것이다.

```ts
const excludedAllergens = new Set(options.excludedAllergens);
return matchingFlavors.filter((flavor) =>
  (!options.hideSoldOut || !flavor.isSoldOut) &&
  !flavor.allergens.some((allergen) => excludedAllergens.has(allergen)) &&
  (!options.lowSugarOnly ||
    matchesBadgeRule(options.badgeRules.lowSugar, flavor.nutrition)) &&
  (!options.highProteinOnly ||
    matchesBadgeRule(options.badgeRules.highProtein, flavor.nutrition))
);
```

filter는 모든 조건을 통과한 맛만 남긴다. some은 각 맛의 성분 중 제외 성분이 한 개라도 포함되는지 찾고, !로 반전해 제외 대상이 없는 맛만 보인다. Set은 값의 포함 여부를 확인하는 데 사용하고 같은 성분의 중복을 제거한다. 저당·고단백 기준이 제공되지 않으면 해당 필터를 비활성화한다. 결과 수를 visibleFlavors.length로 바로 표시한다.

참고로 알레르기 필터는 등록된 성분 데이터와 사용자의 선택에 기반한 정보 기능이며 의학적 안전이나 교차오염 부재를 보장하지 않는다.

#### 4-2. 파란색과 빨간색의 당류 게이지

목표값을 넘으면 빨간색, 목표 이내면 파란색으로 표시한다. 기존의 12/23 개인 당류 목표 연결 기능을 확장한 UI 개선이다.

```tsx
const isSugarOver = totalSugar > sugarGoalG;
<progress
  max={sugarGoalG}
  value={Math.min(totalSugar, sugarGoalG)}
  className={isSugarOver ? "accent-red-600" : "accent-blue-600"}
/>
```

막대는 최대 100%까지만 표시하고 실제 숫자는 초과량을 그대로 보여 준다. 예시: 목표가 40g일 때 선택 합계가 48g이라면 48g / 40g과 빨간 막대, 일부 상품을 해제하여 36g이면 파란 막대를 보여 준다. 단일 맛의 저당 배지와 개인 주문 합계의 게이지는 다른 기준이다.

### 5. 헤더 장바구니 개수 배지 (#37)

기존에는 장바구니에 들어가야 몇 개가 담겨 있는지 알 수 있었다. Header.tsx에 아이콘과 CartCountBadge.tsx를 추가했다.

```tsx
{user && <CartCountBadge memberId={user.member_id} />}
```

서버 컴포넌트인 Header는 로그인 회원 번호를 props로 내려 준다. 브라우저 localStorage는 서버에서 읽을 수 없으므로 배지 컴포넌트는 "use client"로 분리하고 장바구니에서 이미 사용하는 usePreviewCart를 사용한다.

```ts
const raw = usePreviewCart(memberId);
if (!raw) return null;
let count = 0;
for (const item of parsePreviewCart(raw)) {
  if (!Number.isSafeInteger(item?.quantity) || item.quantity < 1) continue;
  count += item.quantity;
}
if (count === 0) return null;
```

실제 코드는 파싱 실패도 try/catch로 처리해 다른 헤더 메뉴까지 깨지지 않게 한다. 배열의 length가 아니라 quantity의 합을 계산한다. 같은 조합 2개가 한 줄, 다른 조합 1개가 한 줄이면 총 3개다. 체크박스로 선택한 수량이 아닌 장바구니의 전체 수량을 나타낸다.

회원별 저장 키와 useSyncExternalStore 기반 구독을 재사용하여 담기·수량 변경·결제 후 삭제·다른 탭 변경에 대응한다. 로그인하지 않은 경우와 수량이 0인 경우에는 배지를 표시하지 않는다.

### 6. 관리자 주문번호 검색

기존 상태·날짜 필터에 추가로 일부 주문번호를 검색할 수 있도록 변경했다.

```sql
AND ($3::text IS NULL OR strpos(lower(o.order_no), lower($3)) > 0)
```

```ts
const keyword = typeof q === "string" ? q.trim() : "";
const filters = [selectedStatus || null, selectedDate, keyword || null];
```

trim으로 앞뒤 공백을 없애고 lower로 대소문자 차이를 줄였다. strpos는 주문번호 문자열에 검색어가 포함되면 위치를 반환한다. 검색 조건이 하나 더 생겼으므로 LIMIT/OFFSET의 파라미터 번호를 $4/$5로 이동한다. COUNT(*)와 목록에는 같은 검색 조건을 적용한다.

GET 폼에서 q, status, date를 URL로 전달하고, 새로 검색할 때 1페이지부터 조회한다. orderListHref는 상세 표시나 상태 변경 이후에도 검색어·날짜·상태·페이지를 유지한다.

### 7. 관리자 토핑 관리 (#68)

기존 toppings 테이블을 재사용했으며 새 DB 테이블을 만들지 않았다.

```text
app/admin/toppings/
├── page.tsx        # 전체 토핑 조회 및 관리 테이블
├── ToppingForm.tsx # 행 단위 수정·판매 스위치
├── fields.ts       # 공통 필드 이름·단위
└── actions.ts      # 관리자 저장, 입력값 및 수정 버전 검사
```

#### 7-1. 판매 중지 토핑도 관리자에는 표시

관리자는 비활성 토핑도 다시 켤 수 있어야 하므로 SELECT 조회 시 is_active=true로 필터링하지 않는다. 가격, 칼로리, 당류, 단백질, 포화지방, 나트륨을 필드 배열로 정의하고 map으로 표 제목과 숫자 입력창을 만든다. 동일한 필드 배열을 화면·서버에서 공유한다.

```ts
export const fields = [
  { name: "price", label: "가격", unit: "원" },
  { name: "calories", label: "칼로리", unit: "kcal" },
  { name: "sugar_g", label: "당류", unit: "g" },
  // 단백질, 포화지방, 나트륨 등은 생략
] as const;
```

as const는 객체 안의 이름·단위를 일반 string이 아니라 구체적인 리터럴 타입으로 유지한다. 입력칸을 다른 표 셀에 놓아도 form 속성으로 동일한 행 저장 폼에 연결한다. 수정 버튼을 누르면 해당 행만 입력창으로 바뀌고 취소하면 원래 값을 표시한다. useTransition으로 저장 처리 중 버튼을 비활성화하고 결과 문구를 표시한다.

#### 7-2. 서버에서 입력값 검증

HTML number 입력 min, max, step만 믿지 않고 Server Action에서 값이 비어 있지 않은지, 정수 또는 소수 첫째 자리 범위인지 다시 확인한다. Number("")가 0이 되므로 먼저 raw.trim()을 검사한다. 음수 및 DB 정수 범위를 넘는 값은 거부한다. 권한 확인도 저장할 때 다시 수행한다.

#### 7-3. 코드 보고 보충한 설명: xmin으로 수정 버전 비교

```sql
UPDATE public.toppings
SET is_active = $1
WHERE topping_id = $2 AND xmin::text = $3
RETURNING xmin::text AS version
```

xmin은 PostgreSQL 행 버전과 관련된 시스템 컬럼이다. 조회할 때 문자열로 가져온 xmin을 저장 조건에 사용해 다른 관리자가 먼저 수정한 경우 덮어쓰지 않는다. 변경된 행이 없으면 새로고침 후 다시 확인하라는 오류를 반환한다. 장기적인 영구 버전 ID로 사용한다는 뜻은 아니다.

판매 스위치는 is_active만 변경하고 영양성분 폼은 price, calories, sugar_g 등만 수정한다. 수정 도중 판매 상태를 바꿔도 작성 중인 입력을 유지하고 새 버전으로 바꾸도록 구성했다. 참고로 PR 설명에 토핑 추가라는 표현도 있으나 이 커밋에서 확인되는 것은 기존 토핑 행 수정·판매 전환이다. 새로운 토핑 생성이나 재고 관리까지 구현했다고 기록하지 않는다.

### 8. 관리자 변경을 주문 화면과 연결

#### 8-1. 탭 사이에 최신 토핑을 읽으라는 신호 전달

```ts
const channel = new BroadcastChannel("opick-toppings");
channel.postMessage("updated");
channel.close();
```

관리자 저장이 성공하면 브라우저의 같은 출처 내 다른 탭에 updated 메시지를 보낸다.

```ts
useEffect(() => {
  const refresh = () => router.refresh();
  const channel = "BroadcastChannel" in window
    ? new BroadcastChannel("opick-toppings") : null;
  channel?.addEventListener("message", refresh);
  window.addEventListener("focus", refresh);
  return () => {
    channel?.close();
    window.removeEventListener("focus", refresh);
  };
}, [router]);
```

토핑 단계에서는 갱신 신호를 받거나 주문 창으로 다시 돌아올 때 router.refresh()로 서버 데이터를 다시 읽는다. 판매 중지된 토핑은 최신 목록과 선택 목록을 비교해 제거하고 남은 토핑은 계속 선택된 상태로 유지한다. useEffect의 반환 함수는 컴포넌트가 떠날 때 채널·이벤트를 정리한다.

BroadcastChannel은 같은 브라우저의 같은 출처 탭에서만 사용하는 통신 방식이다. 다른 기기까지 실시간으로 메시지를 공유하는 서버 푸시가 아니다.

#### 8-2. 장바구니 담기 직전 서버 재검사

오래 화면을 열어 두거나 다른 기기에서 가격·판매 상태가 달라질 수 있다. checkOrderFlavors를 checkOrderOptions로 확장해 현재 로그인 회원, 맛의 유효성, 토핑의 실제 판매 여부와 가격을 체크한다.

```sql
SELECT topping_id, price FROM public.toppings
WHERE is_active AND topping_id = ANY($1::int[])
```

```ts
const prices = new Map(
  result.rows.map((row) => [row.topping_id, row.price]),
);
if (toppings.some((item) =>
  !prices.has(item.id) || prices.get(item.id) !== item.price
)) {
  return "토핑 판매 상태나 가격이 바뀌었어요. 확인 후 다시 담아 주세요.";
}
```

ANY는 ID 배열 중 일치하는 토핑을 조회한다. Map으로 ID와 현재 가격을 연결하면 선택 목록을 돌면서 존재 여부와 가격을 비교할 수 있다. 오류가 생기면 담기를 중단하고 주문 화면을 갱신한다. 이 검사는 기존 모의 결제 서버의 가격·품절 재검증과 별개의 추가 확인 단계다.

### 9. 검증 및 협업

- PR #109에 npx tsc --noEmit 통과, 최신 main 통합을 기록했다.
- #109는 12/28 17:22에 병합됐다. #37과 #68은 이후 한국 시간 12/29 새벽에 종료되었다.
- PR 등록 당시 일반 주문 전체 흐름, 추천 메뉴 주문, 관리자 토핑 가격 변경 후 주문 화면 반영은 미체크였다. 다음 날 실제 시연에서는 일반 주문·추천 메뉴·모의 결제 등을 확인했지만, 관리자 토핑 가격을 실제로 변경 후 복구하는 테스트는 새로 수행하지 않았으므로 별도로 구분한다.
- 주문서 회원 정보 자동 입력과 비회원 주문 등 다른 이슈는 이 커밋의 변경 내용만으로 완료 여부를 단정하지 않는다.

### 10. 수업과 비교·회고

| 학습했던 원리 | 이번 프로젝트에서 확장한 부분 |
| --- | --- |
| React props / useState / map | 공통 주문 단계와 한 행 수정 폼 |
| useEffect / localStorage | 회원별 장바구니 배지 및 탭 간 갱신 |
| JS 검색·filter·배열 | 여러 조건 결합과 품절·알레르기 제외 |
| PostgreSQL GROUP BY / JOIN / UPDATE | 추천 조합 JSON 집계 및 토핑 수정 |
| Next.js Server Action, 폼 | 입력 검증, 관리자 권한, 최신 가격 확인 |

복습할 추가 개념: 리터럴 유니온과 as const, SQL bool_or·json_agg·HAVING, useTransition, xmin, BroadcastChannel, router.refresh.

고객과 관리자 화면은 서로 독립적인 페이지처럼 보이지만 실제로 같은 메뉴 데이터를 사용한다. 관리자가 수정한 값이 주문 계산과 일치해야 하며 브라우저에 저장된 예전 값을 서버에서 무조건 신뢰하면 안 된다. 팀원의 추천 메뉴와 내 주문 화면을 연결하면서 미리 데이터 형태를 맞추는 협업의 필요성도 확인했다.

#### 참고 자료

- [49c9b14 커밋 전체 변경](https://github.com/Elysia0215/Opick/commit/49c9b144a8afb2ec3131bad95685668ea4fb59f7)
- [#109 주문 UX·배지·토핑 관리 PR](https://github.com/Elysia0215/Opick/pull/109)
- [#37 헤더 장바구니 개수](https://github.com/Elysia0215/Opick/issues/37)
- [#68 토핑 관리](https://github.com/Elysia0215/Opick/issues/68)

## 03. 검증 및 트러블슈팅

#109 TypeScript 통과 기록과 실제 시연을 구분한다. 토핑 가격 변경 후 주문 화면 반영·복구는 별도 검증 항목이다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 추천에서 전달한 맛 배열과 사이즈·용기 정보를 주문 흐름에서 유지한다.
- [ ] 배지의 기준이 목록 줄 수가 아니라 quantity의 합인 이유를 설명한다.
- [ ] 테스트 환경에서 관리자 토핑 판매 상태를 변경한 뒤 오래 열린 주문 화면과 담기 전 서버 검증을 확인한다.
