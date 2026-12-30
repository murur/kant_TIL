# 2026-12-29 TIL | OPICK 관리자 공통 CSS·최종 시연·회고

## 01. 학습 개요

- **학습일:** 2026-12-29
- **분류:** Projects/OPICK
- **핵심 키워드:** globals.css, @apply, 관리자 UI, 시연, 주문 중복 방지
- **한 줄 요약:** 관리자 공통 CSS를 적용하고 최종 시연·기존 주문 검증·팀 프로젝트 회고를 정리했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> 2026.12.29 · OPICK 팀 프로젝트 · 최종 발표 준비 및 기술 복습
>
> 당일 커밋, 실제 테스트 시연 기록 및 공개된 최종 발표 자료를 기준으로 작성했다. 팀 전체 기능과 내 담당 기능을 구분한다.

### 1. 작업 순서와 범위

| 한국 시간 | 내용 |
| --- | --- |
| 09:47 | [da39abb](https://github.com/Elysia0215/Opick/commit/da39abb3eb8c2e2b8a8e8413009dfad6a178dfce) 관리자 주문 관리 공통 CSS 적용 |
| 10:10 | [PR #118](https://github.com/Elysia0215/Opick/pull/118) main 병합 |
| 오전~13시 | 시연용 테스트·65초 고객 영상·25초 관리자 영상 준비, 자막·남성 내레이션·확대와 강조 개선 |
| 14:00 | 팀 최종 발표 시작 예정 (8분 발표 + 2분 질의응답) |
| 오후 | 팀 README와 발표 PDF, HTML 자료 저장소 공개 |

오늘의 직접 개발 작업은 관리자 주문 목록과 상세 화면의 디자인 통일이다. 발표 준비와 기능 테스트도 별도로 진행했다. 실제 발표 현장의 평가나 질의응답 결과는 확인하지 않아 작성하지 않는다.

### 2. 관리자 화면의 공통 CSS 적용

#### 2-1. 문제점

주문 관리 기능은 동작했지만 관리자 맛 관리, 토핑 관리 등 다른 화면과 입력창·버튼·표의 모양이 달랐다. 각 컴포넌트에서 비슷한 Tailwind CSS 클래스를 반복하면 이후 색상이나 여백을 바꿀 때 여러 파일을 수정해야 한다.

이번 작업에서는 app/globals.css에 팀이 정의해 둔 관리자 공통 클래스를 재사용했다. globals.css 자체를 전부 새로 정의하는 작업이 아니라 기존 디자인 규칙을 내 화면에 적용했다.

#### 2-2. 변경한 파일

```text
app/admin/orders/page.tsx
app/admin/orders/OrderDetails.tsx
app/admin/orders/[id]/page.tsx
```

세 파일의 제목, 검색창, 검색 버튼, 상태와 날짜 필터, 목록 표, 상세 패널, 페이지 버튼, 오류 안내를 공통 스타일로 변경했다. 새 DB 쿼리나 주문 상태 정책을 추가한 변경은 아니다.

### 3. 코드 복습: globals.css와 공통 클래스

```css
@layer components {
  .admin-title {
    @apply text-[28px] font-bold;
  }
  .admin-card {
    @apply rounded-2xl border border-gray-200 bg-white p-5;
  }
  .admin-card-title {
    @apply text-lg font-bold;
  }
  .admin-table {
    @apply w-full text-sm;
  }
  .admin-table td {
    @apply border-b border-gray-200 px-3 py-3 align-middle;
  }
}
```

위는 기존 globals.css에서 발췌한 규칙이다. @apply는 여러 Tailwind 유틸리티를 공통 클래스에 묶는다. @layer components는 컴포넌트 스타일 레이어로 관리하는 방식이다. 화면별로 반복해서 모서리와 테두리, 여백을 적지 않아도 사용할 수 있다.

#### 3-1. 변경 전과 변경 후

| 영역 | 변경 전 | 변경 후 |
| --- | --- | --- |
| 제목 | text-2xl font-bold | admin-title |
| 검색 입력 | h-10 w-full rounded-lg … | admin-input max-w-xs |
| 검색 버튼 | bg-zinc-900 … | admin-btn admin-btn-main |
| 필터·페이지 번호 | 화면별 Tailwind 조합 | admin-btn admin-btn-small |
| 주문 목록 | 직접 테두리와 셀 여백 작성 | admin-table-box, admin-table |
| 상태 | 개별 둥근 배지 | admin-badge |
| 상세 패널 | rounded-lg border bg-white p-5 | admin-card |
| 선택 행 | bg-zinc-50 | bg-secondary/10 |
| 빈 목록·오류 | 일반 문구 | admin-notice |

```tsx
<h1 id="admin-orders-title" className="admin-title">
  주문 관리
</h1>
<input className="admin-input max-w-xs" />
<button type="submit" className="admin-btn admin-btn-main">
  검색
</button>
```

max-w-xs처럼 해당 페이지에서만 필요한 크기는 유틸리티로 덧붙인다. admin-btn은 공통 버튼 모양, admin-btn-main은 주요 버튼의 파란 배경, admin-btn-small은 작은 높이·여백을 담당한다. small만 쓰면 기본 모양이 빠지므로 admin-btn과 조합한다.

#### 3-2. 공통 표 스타일과 접근성 유지

```tsx
<div className="admin-table-box px-0">
  <table className="admin-table">
    <thead className="bg-gray-50">
      <tr>
        <th scope="col">주문번호</th>
        <th scope="col" className="text-right">금액</th>
      </tr>
    </thead>
    {/* 실제 주문 목록은 생략 */}
  </table>
</div>
```

표의 th, td 규칙에 이미 여백과 선이 있어 각 셀에 같은 클래스를 반복할 필요가 없다. 숫자 정렬은 text-right, 주문 시각 등 폭을 일정하게 보여 줄 값에는 tabular-nums를 사용했다. 표가 좁은 화면에서 가로 스크롤되는 공통 래퍼를 쓴다.

상태를 직접 변경하는 버튼은 아래와 같이 스타일을 바꿨다.

```tsx
<button
  name="nextStatus"
  value={status}
  disabled={isCurrent}
  aria-pressed={isCurrent}
  className={`admin-btn admin-btn-small ${isCurrent
    ? "admin-btn-main disabled:opacity-100" : ""}`}
>
  {isCurrent && <span aria-hidden="true">✓</span>}
  {label}
</button>
```

현재 상태는 클릭할 수 없지만 파란색과 체크가 잘 보여야 하므로 disabled:opacity-100으로 현재 상태의 강조를 유지한다. disabled와 aria-pressed 조건은 원래대로 유지하여 스타일을 바꾸더라도 기능·접근성이 변하지 않게 했다.

### 4. 코드 검사 및 협업

로컬 변경 파일 기준 TypeScript와 ESLint 검사를 통과한 기록이 있다. 변경 사항은 [PR #118](https://github.com/Elysia0215/Opick/pull/118)로 main에 병합됐다. PR 본문 체크리스트는 미체크 상태이므로 빌드까지 모두 통과했다고 새로 주장하지 않는다.

Git 복습: 브랜치 변경 파일을 확인한 뒤 필요한 파일만 stage → commit → push하고 PR로 팀의 main에 반영한다. 커밋과 push는 원격 작업 브랜치에 저장하는 과정이고, PR 병합은 팀 기준 코드에 반영하는 별도 과정이다.

### 5. 최종 시연: 내 담당 기능이 실제 사용자 흐름에서 작동하는지 확인

팀 기능이 연결된 배포 사이트에서 별도 시연용 계정을 사용했다. 다른 회원의 이메일·연락처나 관리자 로그인 정보는 영상에 노출시키지 않도록 처리했다.

#### 5-1. 고객 영상 65초

| 구성 | 보여 준 기능 |
| --- | --- |
| 가입·메인 | 알레르기와 당류 목표 설정, 색깔·럭키 스쿱·취향 추천 |
| 전체 메뉴 | 다양한 맛, 저당·고단백·알레르기 필터, 상세 |
| 주문 | 사이즈·용기, 맛 선택, 개인 게이지, 맛 설명 팝업, 토핑 |
| 추천 조합 | 가벼운 맛 추천을 가져와 선택 |
| 장바구니·결제 | 선택 상품만 모의 결제, 주문 완료 |
| 마이페이지 | 주문 내역 및 동일 메뉴 다시 담기 |

이 중 가입·메인·회원 정보 및 전체 메뉴는 팀원의 영역이며 내가 구현한 기능으로 표현하지 않는다. 내 담당 기능은 사이즈·맛·토핑 주문 흐름, 개인 당류 게이지, 장바구니 및 모의 결제 연동이다.

#### 5-2. 당류 게이지와 선택 주문의 검증 값

실제 시연용 계정의 당류 목표는 40g으로 설정했다. 맛을 고르는 과정에서 예시 영상의 당류 합계가 11.1g에서 27.4g으로 변화했다. 장바구니 두 상품의 합계는 67.4g이지만, 한 상품만 체크한 뒤 36.5g으로 변경되어 목표 이내가 됐다.

이는 12/23에 구현한 개인 목표 게이지와 12/28 파란색/빨간색 표현이 결합해 동작한 사례다. 실제 사용자의 건강 데이터나 서비스 이용 통계가 아니라 테스트 시연 값이다.

한 상품만 선택하여 7,800원 모의 주문을 생성했고 다른 상품은 장바구니에 유지하는 흐름을 확인했다. 실제 결제망에 연결된 결제가 아니다.

#### 5-3. 관리자 영상 25초

새로 만든 테스트 주문의 상태를 준비중 → 픽업가능 → 수령완료 순서로 변경하고 고객 화면에 수령완료가 반영되는 것을 확인했다.

관리자 맛·가격 관리, 회원 정보(테스트 계정), 대시보드도 소개했다. 실서비스 데이터의 가격과 판매 여부를 무단 변경하지 않기 위해 수정 폼과 기존 판매 상태를 보여 주는 방식으로 구성했다. 실제 토핑 가격 변경·복구, 품절 변경 후 다른 기기에서의 반영까지 검증했다는 의미는 아니다. 회원 관리, 맛 관리, 대시보드는 팀원들의 담당 영역도 포함한다.

두 영상은 자막과 남성 AI 내레이션을 추가하여 각각 65초와 25초로 편집했다. 발표장에서 소리가 나오지 않는 경우를 대비하여 무음 자막본도 준비했다. 선택 과정 및 게이지의 변화를 확대·강조했다.

### 6. 최종 발표에서 정리한 기술적 문제 해결

#### 6-1. 대표 문제: 중복 주문 저장 방지

문제는 손님이 결제 버튼을 빠르게 두 번 누르거나 같은 요청이 다시 오면 동일한 주문이 여러 번 저장될 수 있다는 점이었다.

브라우저에서는 useRef의 current를 즉시 true로 바꿔 중복 호출을 줄이고, 상태값으로 버튼을 비활성화한다. 서버는 동일 요청의 고유 주문번호를 사용한다.

```sql
INSERT INTO public.orders (...)
VALUES (...)
ON CONFLICT (order_no) DO NOTHING
RETURNING order_id
```

중복 번호가 이미 존재하면 추가 INSERT를 하지 않고 같은 회원의 기존 주문을 조회하여 반환한다. 같은 요청이 반복되어도 주문을 한 번 저장하도록 설계한 멱등성의 예다. 주문 및 상세 저장은 트랜잭션을 사용해 중간에 실패하면 ROLLBACK한다.

기존 검증 증거: [#38 테스트 결과](https://github.com/Elysia0215/Opick/issues/38#issuecomment-7975075917)에 빠른 더블 클릭으로 4,300원 테스트 주문 한 건만 저장됐다는 확인이 기록돼 있다. 이는 12/23 테스트를 최종 발표에서 재정리한 것이지 오늘 처음 구현한 것이 아니다.

#### 6-2. 동일한 상품 조합의 장바구니 관리

맛과 토핑의 선택 순서를 바꿔 담아도 구성 자체가 같으면 같은 상품이다. 반대로 사이즈·용기·맛의 구성 또는 토핑이 다르면 서로 다른 상품이다.

```ts
// 조합 비교 원리만 단순화한 학습용 코드
const key = JSON.stringify([
  sizeId, containerId,
  [...flavorIds].sort((a, b) => a - b),
  [...toppingIds].sort((a, b) => a - b),
]);
```

sort는 배열을 직접 변경하기 때문에 [...array]로 복사한 뒤 정렬한다. [1, 2]와 [2, 1]은 같은 조합이 되지만 [1, 1, 2]와 [1, 2, 2]는 다르다. 중복 선택이 의미 있는 맛 ID를 Set으로 없애지 않는다. 같은 조합이면 새로운 줄을 추가하는 대신 기존 수량을 늘린다.

#### 6-3. 선택 결제 후 장바구니 수량 관리

전체 상품과 체크된 상품은 다른 목록이다. 선택한 조합과 주문 수량을 Map으로 저장하고 결제 성공 시 기존 장바구니의 수량에서 결제 수량만 차감한다. 수량이 0인 상품만 제거한다. [#82](https://github.com/Elysia0215/Opick/pull/82)의 기존 검증에는 두 상품 중 한 상품만 결제하고 다른 한 상품이 남은 결과가 기록돼 있다.

이 셋은 서로 연결되어 있지만 별개의 문제다. 상품 조합 비교는 브라우저 저장소의 중복 줄 문제, 선택 결제는 결제하지 않은 상품의 보존 문제, 멱등성은 DB에 동일 요청이 겹치는 문제를 해결한다.

### 7. 담당 기능과 최종 산출물

공개 README의 역할 기준으로 내 담당은 주문, 개인 당류 게이지, 장바구니, 모의 결제, 관리자 주문 및 토핑 관리다. 팀 전체 서비스는 Next.js App Router / React / TypeScript / Tailwind CSS, PostgreSQL(Supabase), Vercel, GitHub PR로 구성됐다.

- [OPICK 저장소 및 최종 README](https://github.com/Elysia0215/Opick)
- [개인 당류 게이지 화면](https://github.com/Elysia0215/Opick/blob/main/docs/images/order-gauge.png)
- [최종 발표 PDF](https://github.com/Elysia0215/Opick/blob/main/docs/OPICK-final-presentation.pdf)
- [최종 발표 HTML 저장 PR #129](https://github.com/Elysia0215/Opick/pull/129)

포트폴리오에서는 서비스의 핵심 기능을 설명하고 테스트 근거로 연결한다. 실제 결제, 실제 고객 수, 중복 주문 감소율, 사업 성과 등 확인되지 않은 수치를 쓰지 않는다. 공개 발표 자료에 포함된 시연 파일의 내용이 별도 개선 영상과 동일한지는 확인하지 않았다.

### 8. 기존 수업과 비교

| 수업 개념 | 최종 프로젝트 적용 |
| --- | --- |
| HTML/CSS 선택자·박스 모델·Flex·Grid | 공통 관리자 클래스, 표·입력과 버튼 일관성 |
| React props·useState·커스텀 훅 | 주문 단계·게이지·장바구니 구독 |
| JS 배열·객체·filter·reduce | 동일 조합 및 선택 합계 관리 |
| Next.js Server Action, FormData, PostgreSQL CRUD | 관리자 주문 변경·토핑 수정·주문 DB 저장 |
| Git 브랜치·PR | 팀 기능에 영향 주지 않도록 작업 통합 |

코드 보고 보충한 설명: 공통 스타일을 Tailwind의 components 레이어에 정리하는 방식, 서버 중복 요청 처리, 데이터 일관성과 모의 결제의 검증 차이를 복습한다.

### 9. 프로젝트 회고

기능을 구현하는 것과 팀원의 기능이 모두 연결된 환경에서 정상 작동하는 것은 다른 과정이라는 점을 배웠다. 개인별 당류 목표를 실제 주문 계산에 반영하고 선택된 상품만 결제하는 기능을 구현하면서 서버 데이터 검증의 중요성을 확인했다.

아쉬웠던 점은 데이터 구조와 연동 규칙을 더 일찍 협의하고 팀 기능 통합 테스트를 반복했으면 후반 수정 시간을 줄일 수 있었다는 점이다. 다음 프로젝트에서는 역할별 작업에 앞서 입력·출력 데이터 형태를 합의하고, 작은 PR로 자주 공유하며, 구현 후 테스트 기록을 남기는 방향으로 개선하고 싶다.

#### 참고 자료

- [#118 공통 CSS 변경](https://github.com/Elysia0215/Opick/pull/118)
- [#109 주문 화면 개선 및 토핑 관리](https://github.com/Elysia0215/Opick/pull/109)
- [#38 중복 주문 테스트](https://github.com/Elysia0215/Opick/issues/38)
- [#39 선택 주문 테스트](https://github.com/Elysia0215/Opick/issues/39)
- [#82 장바구니·주문 저장 변경](https://github.com/Elysia0215/Opick/pull/82)

## 03. 검증 및 트러블슈팅

#118 병합, 시연용 주문의 7,800원 모의 결제와 상태 변경은 기록에 있다. 실제 발표 평가나 서비스 이용 성과는 미확인이다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] admin-btn, admin-btn-main, admin-btn-small의 조합을 비교하고 접근성 속성을 유지한다.
- [ ] 당류 목표 40g 기준 선택 상품 합계 변화와 선택 주문의 동작을 재현한다.
- [ ] 중복 주문·동일 조합·선택 결제 세 문제를 각각 원인, 해결, 검증으로 설명한다.
