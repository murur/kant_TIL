# 2026-12-24 TIL | OPICK 관리자 주문 상세·상태 변경·날짜 필터

## 01. 학습 개요

- **학습일:** 2026-12-24
- **분류:** Projects/OPICK
- **핵심 키워드:** Server Action, SQL UPDATE, 동시 수정, LIMIT/OFFSET, timezone
- **한 줄 요약:** 관리자 상세·상태 변경·날짜 필터와 한국 시간 표시를 구현했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> 2026.12.24 · OPICK 팀 프로젝트 · 담당: 장바구니·주문 / 관리자 주문 관리
>
> 12/23의 주문 목록·개인 당류 목표 작업 이후, 내 커밋과 PR을 기준으로 정리한 복습 기록이다. 코드는 핵심 부분을 발췌하거나 설명용으로 단순화했다.

### 1. 오늘 작업 목표와 진행 순서

| 한국 시간 | 작업 | 결과 |
| --- | --- | --- |
| 16:35 | [554d8d5](https://github.com/Elysia0215/Opick/commit/554d8d575f56f9fd36e1139311137cb60d84a1c2) | 관리자 주문 관리 #36 구현 |
| 16:38 | main을 feature/order에 병합 | 팀원의 변경사항 통합 |
| 16:57 | [PR #99](https://github.com/Elysia0215/Opick/pull/99) | main 병합, #36 완료 |
| 17:21 | [719ee84](https://github.com/Elysia0215/Opick/commit/719ee843ebf7ad5c12fca74de49b3174c539eca1) | 한국 시간 표시 수정 (이후 12/28 #109로 병합) |

전날에는 전체 주문의 목록과 상태별 탭을 만드는 단계까지 진행했다. 오늘은 매장 관리자가 주문을 직접 선택해 주문 내용과 수량을 확인하고, 실제 준비 상황에 따라 상태를 바꿀 수 있게 만드는 것이 목표였다.

### 2. 관리자 주문 관리 파일 구조

```text
app/admin/orders/
├── page.tsx           # 목록, 필터, 페이지 이동, 상세 패널
├── OrderDetails.tsx    # 하나의 주문과 상세 상품 조회
├── actions.ts         # 관리자 상태 변경 Server Action
├── order-status.ts    # 상태 표시명, ID 검사, 목록 URL 생성
└── [id]/page.tsx      # 주문별 독립 상세 페이지
```

한 페이지에 모든 SQL과 버튼 로직을 넣기보다는 읽는 화면, 변경하는 서버 함수, 여러 화면에서 재사용하는 상태 규칙을 구분했다.

#### 2-1. 주문 데이터는 서버에서 조회

`page.tsx`와 `[id]/page.tsx`는 서버 컴포넌트다. 조회하기 전에 `await requireAdmin()`으로 관리자 여부를 확인한다. 관리자 메뉴가 화면에서 사라지는 것만으로 접근 제한을 대신할 수 없기 때문이다.

```ts
await requireAdmin();
const [{ id }, { error }] = await Promise.all([params, searchParams]);
const orderId = parseOrderId(id);
if (orderId === null) notFound();
```

URL의 값은 처음부터 숫자로 오는 것이 아니라 문자열이다. 정규식으로 숫자만 허용하고 정수 ID의 범위를 확인한 뒤 잘못된 경로는 처리하지 않는다. Promise.all은 서로 독립적인 값을 함께 기다리는 방식이다.

### 3. 주문 상세: 주문 당시 정보 보존

기존 목록은 주문번호, 주문자 이름, 금액과 상태 위주였다. 주문 상세에서는 용기, 맛, 토핑, 수량, 총 당류와 칼로리 등을 확인해야 한다.

```sql
SELECT o.order_no, o.orderer_name, o.phone,
       o.order_status, o.total_price,
       o.total_sugar_g, o.total_calories
FROM public.orders AS o
WHERE o.order_id = $1
```

SQL의 `$1`에 주문 ID를 별도 전달한다. 문자열에 ID를 직접 이어 붙이지 않아 SQL의 구조와 입력값이 분리된다. 주문자명은 회원 테이블의 현재 이름이 아니라 주문했을 때 입력한 `orders.orderer_name`을 사용한다.

#### 3-1. 주문 상품과 맛·토핑을 읽는 방식

```sql
SELECT i.order_item_id, i.size_name, i.container_name, i.quantity,
       ARRAY(
         SELECT f.flavor_name
         FROM public.order_item_flavors AS f
         WHERE f.order_item_id = i.order_item_id
         ORDER BY f.order_item_flavor_id
       ) AS flavor_names,
       ARRAY(
         SELECT t.topping_name
         FROM public.order_item_toppings AS t
         WHERE t.order_item_id = i.order_item_id
         ORDER BY t.order_item_topping_id
       ) AS topping_names
FROM public.order_items AS i
WHERE i.order_id = $1
ORDER BY i.order_item_id
```

orders에는 주문 전체, order_items에는 구성 상품, 두 상세 테이블에는 각각 선택한 맛과 토핑이 저장된다.

ARRAY 서브쿼리는 한 상품에 해당하는 여러 맛을 배열로 만든다. 맛을 두 칸 선택했는데 같은 맛이라도 중복을 없애지 않으므로 선택한 칸 수를 확인할 수 있다. 주문 후 메뉴 이름이나 가격이 바뀌더라도 주문 때 복사해 둔 상세 정보로 과거 주문을 볼 수 있다.

```ts
items.reduce((sum, item) => sum + item.quantity, 0);
item.flavor_names.join(", ");
```

reduce는 상품의 총수량을 계산하고 join은 이름 배열을 사람이 읽는 문자열로 바꾼다. KANT CAFE의 장바구니 합계 계산과 동일한 배열 처리 원리다.

### 4. 관리자 상태 변경

| DB 값 | 화면 표시 |
| --- | --- |
| paid | 주문완료 |
| preparing | 준비중 |
| ready | 픽업가능 |
| done | 수령완료 |
| canceled | 취소 |

고객이 결제를 완료했다는 것과 매장에서 상품을 수령했다는 것은 다른 상태다. 문자열 표기를 order-status.ts에 모아 목록·상세에서 같은 한국어 표현을 사용한다.

```ts
export function getAvailableStatuses(status: string) {
  return Object.keys(statusLabels).filter((option) => option !== status);
}
const updateStatus = changeOrderStatus.bind(
  null, orderId, order.order_status, listQuery,
);
```

bind로 주문 ID, 현재 상태와 목록 조건을 먼저 연결한다. 실제 버튼에서 제출한 FormData의 nextStatus가 마지막 인수로 전달된다. 현재 상태 버튼은 disabled 및 aria-pressed로 구분하고 체크 표시도 보여 준다.

주의: 이 날짜의 구현은 현재 상태를 제외한 다른 상태를 허용한다. 순차 전환만 강제하는 별도 상태 머신은 아니다. 취소 버튼도 같은 변경 함수로 처리한다.

#### 4-1. 화면과 Server Action의 권한 검증

Server Action은 화면을 통해서만 호출된다고 가정하면 안 된다. actions.ts에서도 requireAdmin()을 다시 호출한다. 잘못된 주문 ID 및 정의되지 않은 상태로의 변경도 검사한다.

#### 4-2. 코드 보고 보충한 설명: 동시 수정 방지

```ts
const result = await pool.query(
  `UPDATE public.orders
   SET order_status = $1
   WHERE order_id = $2 AND order_status = $3`,
  [nextStatus, orderId, currentStatus],
);
changed = result.rowCount === 1;
```

단순히 order_id만 조건으로 UPDATE하면 오래 전에 열린 관리자 화면이 방금 다른 관리자가 바꾼 상태를 덮어쓸 수 있다.

예를 들어 두 관리자가 paid인 주문을 읽은 상황을 생각해 본다. A가 먼저 preparing으로 바꾼 뒤 B가 이전 화면으로 취소 요청을 보내면 WHERE의 currentStatus 조건이 일치하지 않는다. 변경된 행 수가 0이므로 stale 오류를 표시하고 현재 상태를 다시 보도록 안내한다. 이 방식은 낙관적 동시성 제어의 간단한 예시다. 모든 가능한 동시 수정 문제를 완전히 제거한다는 뜻은 아니다.

```ts
revalidatePath("/admin/orders");
revalidatePath(path);
revalidatePath("/mypage");
revalidatePath(`/orders/${orderId}/complete`);
redirect(returnTo());
```

저장 성공 후 관리자 목록·상세, 고객 마이페이지와 주문 완료 경로를 갱신 대상으로 지정한다. 같은 페이지에서 보고 있던 상태 및 날짜 필터가 사라지지 않도록 목록 URL을 다시 구성한다. 다른 사용자의 열린 브라우저가 자동으로 실시간 갱신된다는 뜻은 아니며, 재조회·새로고침 시 변경 상태를 읽는다.

### 5. 날짜 필터와 페이지네이션

#### 5-1. LEFT JOIN과 주문일 필터

orders를 기준으로 members를 LEFT JOIN한다. 연결 가능한 회원 정보가 없더라도 주문은 유지되는 구조다. 현재 비회원 주문을 추가로 구현했다는 의미는 아니다.

날짜 필터는 전체·오늘·어제·1주일·1달을 선택할 수 있도록 만들었다. 기준 날짜를 한국 시간으로 구하는 SQL과 CASE 조건을 공통 orderFilter에 넣었다. 어제의 하한은 한국 기준 어제 0시, 상한은 오늘 0시 미만이다.

```sql
CROSS JOIN (
  SELECT (CURRENT_TIMESTAMP AT TIME ZONE 'Asia/Seoul')::date AS today
) AS dates
WHERE ($1::text IS NULL OR o.order_status = $1)
```

위는 실제 필터의 일부다. week는 오늘을 포함한 7일 범위, month는 코드의 1개월 간격 계산으로 하한을 지정한다. 날짜만 다르게 보여 주는 것과 실제 DB 행의 필터 경계를 올바르게 정하는 일을 구분했다.

#### 5-2. 건수와 목록의 조건을 동일하게 유지

```ts
const pageSize = 10;
const totalPages = Math.max(1, Math.ceil(Number(count) / pageSize));
const currentPage = Math.min(requestedPage, totalPages);
```

COUNT(*)와 목록 조회에 같은 orderFilter, 같은 필터 값을 전달한다. 목록에만 조건을 넣으면 총 페이지 수가 어긋날 수 있다. PostgreSQL COUNT 값은 pg에서 문자열로 읽힐 수 있어서 Number로 변환한다.

```sql
ORDER BY o.created_at DESC, o.order_id DESC
LIMIT $3 OFFSET $4
```

LIMIT은 한 번에 읽는 10개 주문, OFFSET은 건너뛸 주문 개수다. 1페이지는 0, 2페이지는 10, 3페이지는 20을 넘겨 준다. 생성 시간이 같은 주문도 ID 내림차순으로 정렬하여 안정적인 기준을 만든다. 현재 페이지 주변 최대 5개 번호를 표시하고 상태/날짜를 변경하면 1페이지로 돌아간다.

### 6. 한국 시간 표시 수정

[719ee84](https://github.com/Elysia0215/Opick/commit/719ee843ebf7ad5c12fca74de49b3174c539eca1)에서 목록의 표시식을 다음과 같이 수정했다.

```sql
-- 변경 전
to_char(o.created_at AT TIME ZONE 'Asia/Seoul', 'YYYY-MM-DD HH24:MI')
-- 변경 후
to_char(o.created_at + interval '9 hours', 'YYYY-MM-DD HH24:MI')
```

UTC 저장 기준을 화면의 한국 시간 표기로 맞추려는 수정이다. 예를 들어 UTC 12월 24일 01:00이면 한국 시간 10:00에 해당한다. DB 컬럼 타입(timestamp/timestamptz) 및 세션 시간대에 따라 시간대 함수 결과가 달라지므로 무조건 9시간을 더하는 방식이 모든 서비스에 맞는 것은 아니다. 표시와 날짜 필터의 기준이 일치하는지 자정 경계에서 검증해야 한다. 팀원의 대시보드 시간 기준 수정 [#101](https://github.com/Elysia0215/Opick/pull/101)도 참고한다.

### 7. 실제 검증 내용과 남은 확인

- PR #99에서 테스트 주문의 주문완료 상태를 수령완료로 변경하고 해당 목록에 반영되는 것을 확인했다고 기록했다.
- 날짜 필터와 페이지 번호 이동을 확인했다는 체크 항목이 있다.
- #99는 12/24 main에 병합되었다. 17:21 시간 표시 수정은 후속 #109에 포함되어 12/28 병합되었다.
- 여러 관리자의 동시 요청, 자정 전후 날짜 경계, 취소 및 권한 거부 등은 별도의 회귀 테스트로 확인할 항목이다. 모든 경우가 테스트되었다고 기록하지 않는다.

### 8. 기존 수업과 비교

| 수업에서 학습한 내용 | OPICK에서 적용·확장한 내용 |
| --- | --- |
| PostgreSQL SELECT / JOIN / UPDATE / WHERE | 주문 상세 조회와 현재 상태 조건을 포함한 UPDATE |
| RETURNING, rowCount | 변경 성공 여부와 동시 수정 실패 판정 |
| Next.js 동적 경로, Server Action | 관리자 상세 경로, formData 전달, 권한 재검사 |
| JS 배열 map / reduce / filter | 상태 버튼과 상품 배열, 총수량 |
| Tailwind Grid/Flex | 왼쪽 목록과 오른쪽 상세 패널 |

코드 보고 보충한 설명: 동시성 제어, SQL 날짜 타입, 페이지네이션, revalidatePath, 함수 bind는 단순 CRUD보다 한 단계 더 확장된 개념이다.

### 9. 복습과 회고

서버에서 주문을 저장하는 고객 기능만 완성해도 실제 매장 서비스가 끝나는 것은 아니다. 매장에서도 주문 내용과 진행 상태를 확인하고, 고객 역시 같은 상태를 확인할 수 있어야 서비스의 흐름이 완성된다.

특히 UPDATE 조건과 변경된 행 수를 확인하는 부분을 복습했다. 화면에서 정상적으로 보이는 것과 여러 요청이 겹쳐도 데이터가 올바르게 저장되는 것은 다른 문제다.

#### 참고 자료

- [#36 관리자 주문 목록·상태 변경](https://github.com/Elysia0215/Opick/issues/36)
- [#99 관리자 주문 관리 구현](https://github.com/Elysia0215/Opick/pull/99)
- [#101 팀 대시보드](https://github.com/Elysia0215/Opick/pull/101)
- [#109 후속 병합](https://github.com/Elysia0215/Opick/pull/109)

## 03. 검증 및 트러블슈팅

#99에서는 테스트 주문 상태 변경과 날짜 필터·페이지 이동을 확인했다. 시간대 경계와 동시 수정은 별도 회귀 테스트 항목이다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] UPDATE에 현재 상태를 조건으로 추가하는 이유와 rowCount 의미를 설명한다.
- [ ] 같은 필터로 COUNT와 목록을 읽고 LIMIT/OFFSET을 계산한다.
- [ ] 테스트 주문과 한국 시간 자정 전후 데이터를 사용해 상태와 날짜 표시를 점검한다.
