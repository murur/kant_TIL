# KANT TIL

KANT 부트캠프에서 매일 학습한 내용을 기록하고 복습하는 저장소입니다.
Notion에 작성한 학습 기록을 수업 주제별 Markdown으로 정리했습니다. 코드, 실습 과정, 오류 원인 및 검증 결과는 원문 기준으로 보존했습니다.

**수록 기간:** 2026-11-02 ~ 2026-12-29 (총 39일)

## 학습 분야

| 분야 | 기록 수 | 내용 |
| --- | ---: | --- |
| [Git](Git/) | 2 | 터미널, 저장소, 브랜치 |
| [Python/Basics](Python/Basics/) | 6 | Python 문법, 함수, OOP, 미니 프로젝트 |
| [Docker](Docker/) | 2 | 컨테이너와 개발 환경 |
| [SQL](SQL/) | 4 | PostgreSQL 및 Python DB 연동 |
| [Python/Data-Analysis](Python/Data-Analysis/) | 2 | NumPy, Pandas, 탐색적 분석 |
| [Python/Machine-Learning](Python/Machine-Learning/) | 3 | 시각화, 회귀, SGD |
| [Frontend/HTML-CSS](Frontend/HTML-CSS/) | 2 | HTML, CSS, Flex, Grid |
| [Frontend/JavaScript](Frontend/JavaScript/) | 3 | JS 문법, DOM, 비동기 |
| [Frontend/React](Frontend/React/) | 5 | React, TypeScript, Tailwind, Vercel |
| [Frontend/Next.js](Frontend/Next.js/) | 3 | App Router, Server Action, CRUD |
| [Projects/OPICK](Projects/OPICK/) | 7 | 팀 프로젝트 기획·구현·검증 |

## 날짜별 학습 목차

### Git

- 2026-11-02 · [Git·터미널 기본 명령과 Python 기초](Git/2026-11-02_git-terminal-python-basics.md) — Git과 터미널 기본 명령어
- 2026-12-17 · [팀 저장소 복제와 브랜치 생성](Git/2026-12-17_team-clone-branch.md) — O’Pick 팀 저장소를 복제하고, 폴더 위치와 원격을 확인한 뒤 feature/opick 브랜치를 만들었다.

### Python/Basics

- 2026-11-03 · [딕셔너리·집합·조건문·반복문](Python/Basics/2026-11-03_collections-control-flow.md) — 딕셔너리·집합·제어문과 반복문으로 숫자 맞추기 게임 만들기
- 2026-11-04 · [함수와 가위바위보](Python/Basics/2026-11-04_functions-rock-paper-scissors.md) — 함수와 가위바위보 미니 프로젝트
- 2026-11-05 · [클래스와 인스턴스](Python/Basics/2026-11-05_classes-objects.md) — 클래스 이해와 은행 계좌와 장바구니 예시 생성
- 2026-11-06 · [가위바위보 과제 실습](Python/Basics/2026-11-06_rock-paper-scissors-practice.md) — 과제 풀이 중…
- 2026-11-09 · [객체지향과 게임 프로젝트](Python/Basics/2026-11-09_oop-game.md) — 가위바위보 게임, 객체지향
- 2026-11-11 · [쇼핑몰 장바구니 프로젝트](Python/Basics/2026-11-11_shopping-cart.md) — 쇼핑몰 장바구니 프로젝트

### Docker

- 2026-11-12 · [Docker 기본 개념과 컨테이너](Docker/2026-11-12_docker-basics.md) — docker 설정 하는방법과 구성 요소
- 2026-11-13 · [PostgreSQL과 Docker CLI](Docker/2026-11-13_postgresql-docker-cli.md) — PostgreSQL과 Docker CLI

### SQL

- 2026-11-16 · [테이블 설계와 제약조건](SQL/2026-11-16_schema-constraints.md) — 테이블을 만들고 데이터를 등록하면서 기본 키와 외래 키가 테이블을 어떻게 연결하는지, 그리고 UNIQUE와 ON DELETE CASCADE가 어떤 규칙을 만드는지 배웠다.
- 2026-11-17 · [데이터 입력과 조회](SQL/2026-11-17_insert-select.md) — 데이터를 채우고 원하는 데이터만 출력 하는 방법
- 2026-11-18 · [SQL 조건·집계·조인·서브쿼리](SQL/2026-11-18_queries-aggregates-joins.md) — SQL 조건 조회 집계 조인과 서브쿼리
- 2026-11-19 · [DML·RETURNING·Python 연동](SQL/2026-11-19_dml-returning-python.md) — INSERT, UPDATE, DELETE와 RETURNING으로 데이터를 변경하고 결과를 확인

### Python/Data-Analysis

- 2026-11-20 · [NumPy·Pandas와 지출 데이터](Python/Data-Analysis/2026-11-20_numpy-pandas.md) — 지출 기록으로 배열 연산, DataFrame, 조건 필터, 정렬, 파생 컬럼과 그룹 집계를 연습
- 2026-11-23 · [타이타닉 통계와 결측치](Python/Data-Analysis/2026-11-23_titanic-missing-values.md) — 타이타닉 데이터 기초 통계와 결측치 탐색·처리

### Python/Machine-Learning

- 2026-11-24 · [데이터 시각화와 회귀 평가](Python/Machine-Learning/2026-11-24_visualization-regression.md) — 매출 그래프와 주택 상관계수, 오피스텔 가격 예측과 회귀 평가
- 2026-11-25 · [선형회귀와 SGD 학습](Python/Machine-Learning/2026-11-25_linear-regression-sgd.md) — 성적 예측으로 선형회귀와 평가 지표, SGD 학습 과정 시각화
- 2026-11-26 · [다중회귀·스케일링·SGD](Python/Machine-Learning/2026-11-26_multiple-regression-scaling.md) — 다중 선형회귀, 학습·테스트 분리, StandardScaler·SGD와 얼굴 이미지 탐색

### Frontend/HTML-CSS

- 2026-11-30 · [HTML 시맨틱 태그와 폼](Frontend/HTML-CSS/2026-11-30_html-semantic-form.md) — HTML 문서 구조, 회원가입 폼과 시맨틱 태그로 프로필 구성
- 2026-12-01 · [CSS 선택자·박스 모델·Flex·Grid](Frontend/HTML-CSS/2026-12-01_css-layout.md) — CSS 선택자와 박스 모델, Flex·Grid로 화면 배치

### Frontend/JavaScript

- 2026-12-02 · [JavaScript 변수·반복문·이벤트](Frontend/JavaScript/2026-12-02_variables-loops-events.md) — JavaScript 변수·조건문·반복문, 배열 집계와 버튼 클릭 이벤트 실습
- 2026-12-03 · [함수·콜백·배열·JSON](Frontend/JavaScript/2026-12-03_functions-arrays-json.md) — 호이스팅과 TDZ, 함수·콜백, 배열·객체·JSON, 상품 재고 금액 계산 실습
- 2026-12-04 · [DOM·이벤트·예외·비동기](Frontend/JavaScript/2026-12-04_dom-async-fetch.md) — DOM 선택·조작, click/input/submit 이벤트, try/catch/finally와 throw, 스프레드·옵셔널 체이닝, Promise·async/await·fetch 실습

### Frontend/React

- 2026-12-07 · [React·TypeScript·Tailwind 기초](Frontend/React/2026-12-07_react-typescript-tailwind.md) — npm·Day.js를 실행하고 React·TypeScript·Tailwind로 카페 메뉴 카드와 장바구니 화면의 뼈대를 구성했다.
- 2026-12-08 · [props·useState와 장바구니](Frontend/React/2026-12-08_props-state-cart.md) — 어제 코드 이후 추가된 map·props·useState로 메뉴 데이터를 연결하고, 담기 콜백·불변 배열 갱신·조건부 렌더링·합계 계산을 구현했다.
- 2026-12-09 · [검색·로컬 저장소·API](Frontend/React/2026-12-09_search-storage-api.md) — React 카페의 메뉴 검색, 장바구니 저장·주문 폼, Python 서버 메뉴 연동까지 3개 커밋으로 실습했다.
- 2026-12-10 · [커스텀 훅과 Context](Frontend/React/2026-12-10_custom-hooks-context.md) — 커스텀 훅으로 장바구니를 분리하고, API 실패 시 예제 메뉴 표시·주문 후 비우기·고객 Context를 구현했다.
- 2026-12-11 · [Vercel 배포와 Tailwind UI](Frontend/React/2026-12-11_vercel-tailwind-ui.md) — KANT CAFE를 배포할 때 정적 JSON 대체 경로를 확인하고, Tailwind로 버튼·배지·카드를 만들었다.

### Frontend/Next.js

- 2026-12-14 · [Next.js 라우팅과 로딩](Frontend/Next.js/2026-12-14_app-router-routing.md) — Next.js App Router에서 목록·상세 경로를 연결하고, 샘플 데이터와 좋아요 버튼, 로딩·404 화면을 분리했다.
- 2026-12-15 · [Server Action과 PostgreSQL 연결](Frontend/Next.js/2026-12-15_server-actions-postgresql.md) — 글 작성 폼을 Server Action에 연결하고, PostgreSQL 접속 확인용 API를 별도로 만들었다.
- 2026-12-16 · [PostgreSQL 게시글 CRUD](Frontend/Next.js/2026-12-16_postgresql-crud.md) — 샘플 배열을 PostgreSQL 조회로 바꾸고, 서버 액션으로 글 작성·수정·삭제를 연결했다.

### Projects/OPICK

- 2026-12-18 · [팀 회의와 기능명세서](Projects/OPICK/2026-12-18_requirements.md) — 배스킨라빈스 테마 팀 프로젝트의 기능을 우선순위·담당자·구현 상태로 정리하고, 장바구니와 모의 결제의 동작 기준을 구분했다.
- 2026-12-21 · [장바구니 구현과 수업 비교](Projects/OPICK/2026-12-21_cart-implementation.md) — KANT CAFE의 장바구니와 kant-blog의 서버 조회를 OPICK에 적용하고, 조합 비교·단계별 URL·탭 저장소 구독을 새로 학습했다.
- 2026-12-22 · [메뉴 DB 연동과 주문 PR](Projects/OPICK/2026-12-22_catalog-db-orders.md) — 샘플 주문 옵션을 Supabase 조회로 전환하고, 공통 메뉴·필터·선택 상품 합계 및 모의 결제를 연결하여 PR #76을 main에 병합했다.
- 2026-12-23 · [주문 검증·관리자 목록·당류 목표](Projects/OPICK/2026-12-23_order-validation-admin-sugar.md) — 중복·선택 주문 검증 및 이슈 마감, 주문 UI 개선(#88), 관리자 주문 목록·상태 필터와 마이페이지 당류 목표 연동(#92, 병합 전). 전날 #82 DB 저장과 회원별 장바구니도 보충 복습했다.

- 2026-12-24 · [관리자 주문 상세·상태 변경·한국 시간](Projects/OPICK/2026-12-24_admin-orders-status-timezone.md) — 관리자 주문 상세 조회, 상태 변경과 동시 수정 방지, 날짜 필터·페이지네이션, 한국 시간 표시를 구현하고 #99를 병합했다.
- 2026-12-28 · [주문 UX·추천 연동·장바구니 배지·토핑 관리](Projects/OPICK/2026-12-28_order-ux-cart-badge-toppings.md) — 주문 단계·추천 조합·맛 필터·당류 색상을 개선하고 회원별 장바구니 배지, 주문번호 검색, 토핑 관리 및 최신 데이터 검증을 구현했다 (#109).
- 2026-12-29 · [관리자 공통 CSS·최종 시연·회고](Projects/OPICK/2026-12-29_admin-css-final-demo-retrospective.md) — 관리자 주문 관리에 globals.css 공통 클래스를 적용해 #118을 병합하고, 손님·관리자 시연과 주문 검증, 기술적 문제 해결을 최종 발표 자료로 정리했다.

## 기록 규칙

- 기존 수업 주제의 폴더에 `YYYY-MM-DD_topic.md`를 추가합니다.
- 같은 날짜라도 독립된 수업 주제라면 별도 기록으로 구분하고, 팀 프로젝트는 `Projects/프로젝트명` 아래에 모읍니다.
- 코드와 실제 확인 결과를 구분하고, 보충 설명이나 미검증 항목은 명시합니다.
- 공개 저장소에는 연락처·비밀번호·환경 변수 값·비공개 Notion 링크 및 강의 원본 캡처를 넣지 않습니다. 예시 값으로 바꾸고 캡처 설명은 남겼습니다.
- 각 노트는 작성 당시의 학습 기록입니다. 이후 변경된 프로젝트 상태와 구분합니다.
