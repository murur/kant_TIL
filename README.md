# KANT TIL

KANT 부트캠프에서 매일 학습한 내용을 기록하고 복습하는 저장소입니다.
Notion에 작성한 학습 기록을 수업 주제별 Markdown으로 정리했습니다. 코드, 실습 과정, 오류 원인 및 검증 결과는 원문 기준으로 보존했습니다.

**수록 기간:** 2026-11-02 ~ 2026-12-30 (총 40일)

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
| [Backend/FastAPI](Backend/FastAPI/) | 1 | Python API, 데이터 모델, 경로·입력 검증과 오류 처리 |
| [Projects/OPICK](Projects/OPICK/) | 7 | 팀 프로젝트 기획·구현·검증 |

## 날짜별 학습 목차

### Git

- 2026-11-02 · [Git·터미널과 Python 기초](Git/2026-11-02_git-terminal-python-basics.md) — 터미널에서 파일을 만들고 Git으로 변경 이력을 기록하며 Python 기본 자료형을 실습했다.
- 2026-12-17 · [Git 팀 저장소 복제·브랜치 생성](Git/2026-12-17_team-clone-branch.md) — OPICK 팀 저장소를 복제하고 프로젝트 폴더·원격·작업 브랜치를 확인했다.

### Python/Basics

- 2026-11-03 · [Python 딕셔너리·집합·조건문·반복문](Python/Basics/2026-11-03_collections-control-flow.md) — 키 기반 조회와 중복 제거, 조건·반복을 조합해 회원 처리와 숫자 맞추기 게임을 학습했다.
- 2026-11-04 · [Python 함수·스코프와 가위바위보](Python/Basics/2026-11-04_functions-rock-paper-scissors.md) — 함수 정의·기본 인수·반환값·스코프를 학습하고 가위바위보 입력 검증과 승패 흐름을 실습했다.
- 2026-11-05 · [Python 클래스·인스턴스와 장바구니](Python/Basics/2026-11-05_classes-objects.md) — 클래스와 인스턴스의 관계를 이해하고 은행 계좌·상품·장바구니에 적용했다.
- 2026-11-06 · [Python 가위바위보 과제: 함수 분리와 초안](Python/Basics/2026-11-06_rock-paper-scissors-practice.md) — 가위바위보 3판 2선승제 과제의 초기 코드에서 제목·이름 입력·컴퓨터 선택 함수를 분리했다.
- 2026-11-09 · [Python 함수형 게임과 객체지향](Python/Basics/2026-11-09_oop-game.md) — 가위바위보의 입력·판정·기록을 함수로 분리하고 클래스·상속·메서드 재정의를 복습했다.
- 2026-11-11 · [Python 객체지향 쇼핑몰 장바구니](Python/Basics/2026-11-11_shopping-cart.md) — 상품·장바구니·쿠폰 클래스를 분리하고 재고·수량·합계·배송비의 역할을 학습했다.

### Docker

- 2026-11-12 · [Docker 이미지·컨테이너·Compose](Docker/2026-11-12_docker-basics.md) — Docker의 이미지·컨테이너·포트·볼륨과 Compose를 실습하며 개발 환경 재현 방식을 이해했다.
- 2026-11-13 · [Docker와 PostgreSQL CLI·데이터 보존](Docker/2026-11-13_postgresql-docker-cli.md) — Docker로 PostgreSQL을 실행하고 psql·SQL 파일·볼륨을 관리하는 방법을 학습했다.

### SQL

- 2026-11-16 · [PostgreSQL 테이블 설계·PK·FK·제약조건](SQL/2026-11-16_schema-constraints.md) — 회원관리 DB에서 회원·종목·강좌·사물함을 연결하며 기본 키, 외래 키, UNIQUE 등을 학습했다.
- 2026-11-17 · [PostgreSQL 데이터 입력·SELECT 조건 조회](SQL/2026-11-17_insert-select.md) — 수강 신청과 강사 테이블을 연결하고 시드 데이터를 활용해 조회 조건과 계산 열을 실습했다.
- 2026-11-18 · [PostgreSQL 집계·JOIN·서브쿼리](SQL/2026-11-18_queries-aggregates-joins.md) — 조건과 정렬부터 집계·조인·서브쿼리까지 학습하며 회원과 강좌 데이터를 분석했다.
- 2026-11-19 · [PostgreSQL DML·RETURNING과 Python 연동](SQL/2026-11-19_dml-returning-python.md) — DDL 이후 데이터 변경문과 RETURNING을 사용하고 Python에서 PostgreSQL 쿼리를 호출했다.

### Python/Data-Analysis

- 2026-11-20 · [NumPy·Pandas 지출 데이터 분석](Python/Data-Analysis/2026-11-20_numpy-pandas.md) — 지출 기록으로 배열 연산과 DataFrame 조회·필터·수정·그룹 집계를 실습했다.
- 2026-11-23 · [Pandas 타이타닉 통계·결측치 처리](Python/Data-Analysis/2026-11-23_titanic-missing-values.md) — 타이타닉 데이터의 구조와 기초 통계를 확인하고 평균·최빈값·범주로 결측치를 처리했다.

### Python/Machine-Learning

- 2026-11-24 · [데이터 시각화·상관계수와 선형회귀](Python/Machine-Learning/2026-11-24_visualization-regression.md) — 매출 그래프, 주택 데이터 상관계수, 오피스텔 면적·가격 예측 및 회귀 평가를 학습했다.
- 2026-11-25 · [선형회귀·회귀 평가와 SGD 학습](Python/Machine-Learning/2026-11-25_linear-regression-sgd.md) — 학생 성적 예측을 통해 선형회귀 계수·절편·평가 지표 및 SGD 학습을 시각화했다.
- 2026-11-26 · [다중선형회귀·스케일링·SGD](Python/Machine-Learning/2026-11-26_multiple-regression-scaling.md) — 여러 입력으로 회귀 모델을 학습하고 학습·테스트 분리, 스케일링, SGD, 얼굴 이미지 데이터 탐색을 실습했다.

### Frontend/HTML-CSS

- 2026-11-30 · [HTML 문서 구조·시맨틱 태그·폼](Frontend/HTML-CSS/2026-11-30_html-semantic-form.md) — HTML 문서, 이미지·링크·표와 회원가입 폼, 시맨틱 태그로 프로필 화면을 구성했다.
- 2026-12-01 · [CSS 선택자·박스 모델·Flex·Grid](Frontend/HTML-CSS/2026-12-01_css-layout.md) — CSS 선택자와 박스 모델, Flex·Grid를 활용하여 화면 배치와 반응형 구조를 학습했다.

### Frontend/JavaScript

- 2026-12-02 · [JavaScript 변수·배열·조건문·반복문](Frontend/JavaScript/2026-12-02_variables-loops-events.md) — JavaScript 변수, 조건·반복, 배열 집계와 클릭 이벤트를 실습했다.
- 2026-12-03 · [JavaScript 함수·콜백·객체·JSON](Frontend/JavaScript/2026-12-03_functions-arrays-json.md) — 선언 위치에 따른 동작, 함수와 콜백, 배열·객체·JSON으로 상품 재고 계산을 실습했다.
- 2026-12-04 · [JavaScript DOM·이벤트·예외 처리·비동기](Frontend/JavaScript/2026-12-04_dom-async-fetch.md) — DOM 조작, 사용자 이벤트, 예외 처리와 비동기 fetch 요청을 실습했다.

### Frontend/React

- 2026-12-07 · [React·TypeScript·Tailwind 입문](Frontend/React/2026-12-07_react-typescript-tailwind.md) — Vite 기반 React·TypeScript 프로젝트를 만들고 카페 메뉴 카드와 장바구니 UI의 초기 구조를 구성했다.
- 2026-12-08 · [React props·useState와 불변 장바구니](Frontend/React/2026-12-08_props-state-cart.md) — 메뉴 데이터를 카드에 연결하고 장바구니 상태, 동일 메뉴 수량 증가, 합계와 조건부 렌더링을 구현했다.
- 2026-12-09 · [React 메뉴 검색·localStorage·API 연동](Frontend/React/2026-12-09_search-storage-api.md) — 메뉴 검색, 장바구니 저장·주문 폼 및 Python 서버 메뉴 API 연동을 구현했다.
- 2026-12-10 · [React 커스텀 훅·Context와 API 대체](Frontend/React/2026-12-10_custom-hooks-context.md) — 상태 로직을 커스텀 훅으로 분리하고 API 실패 대체 메뉴, 주문 후 비우기, 고객 Context를 실습했다.
- 2026-12-11 · [Vercel 배포와 Tailwind CSS UI](Frontend/React/2026-12-11_vercel-tailwind-ui.md) — 카페의 정적 JSON 대체 경로와 Vercel 배포 준비, 공지·버튼·배지·카드 디자인을 실습했다.

### Frontend/Next.js

- 2026-12-14 · [Next.js App Router·목록·상세·로딩](Frontend/Next.js/2026-12-14_app-router-routing.md) — Next.js 프로젝트 생성과 Git 연결, 공통 레이아웃, 게시글 목록·상세 및 로딩·404·좋아요 버튼을 학습했다.
- 2026-12-15 · [Next.js Server Action·폼과 PostgreSQL 연결](Frontend/Next.js/2026-12-15_server-actions-postgresql.md) — 글 작성 폼과 서버 응답을 연결하며 PostgreSQL 접속 확인 API를 만들었다.
- 2026-12-16 · [Next.js·PostgreSQL 게시글 CRUD](Frontend/Next.js/2026-12-16_postgresql-crud.md) — 샘플 데이터를 PostgreSQL로 옮겨 글 조회·작성·수정·삭제를 서버 액션으로 연결했다.

### Backend/FastAPI

- 2026-12-30 · [FastAPI 백엔드 기초와 API 라우팅](Backend/FastAPI/2026-12-30_fastapi-basics-routing.md) — 3차 커밋까지 기본 API, 쿼리 계산, Pydantic·Enum·Field, 상품 딕셔너리 조회와 404 처리를 정리했다.

### Projects/OPICK

- 2026-12-18 · [OPICK 팀 회의·기능명세서](Projects/OPICK/2026-12-18_requirements.md) — 팀 프로젝트의 기능명세와 사용자 주문 흐름·담당 범위를 정의했다.
- 2026-12-21 · [OPICK 장바구니 구현·수업 비교](Projects/OPICK/2026-12-21_cart-implementation.md) — KANT CAFE 장바구니와 Next.js 서버 조회의 개념을 OPICK의 커스텀 조합·단계별 주문에 적용했다.
- 2026-12-22 · [OPICK 메뉴 DB 연동·선택 주문·PR](Projects/OPICK/2026-12-22_catalog-db-orders.md) — 샘플 메뉴 옵션을 DB 조회로 전환하고 선택 상품 합계·모의 결제를 연동하여 PR을 병합했다.
- 2026-12-23 · [OPICK 중복 주문 검증·관리자 목록·당류 목표](Projects/OPICK/2026-12-23_order-validation-admin-sugar.md) — 중복·선택 주문을 검증하고 관리자 주문 목록·개인 당류 목표 및 주문 UI를 개선했다.

- 2026-12-24 · [OPICK 관리자 주문 상세·상태 변경·날짜 필터](Projects/OPICK/2026-12-24_admin-orders-status-timezone.md) — 관리자 상세·상태 변경·날짜 필터와 한국 시간 표시를 구현했다.
- 2026-12-28 · [OPICK 주문 UX·추천 연동·장바구니 배지·토핑 관리](Projects/OPICK/2026-12-28_order-ux-cart-badge-toppings.md) — 주문 단계·추천 연동·알레르기 필터, 장바구니 배지와 관리자 토핑 변경 검사를 구현했다.
- 2026-12-29 · [OPICK 관리자 공통 CSS·최종 시연·회고](Projects/OPICK/2026-12-29_admin-css-final-demo-retrospective.md) — 관리자 공통 CSS를 적용하고 최종 시연·기존 주문 검증·팀 프로젝트 회고를 정리했다.

## 공통 TIL 양식

모든 날짜의 제목은 `YYYY-MM-DD TIL | 학습 주제`로 통일하고, 아래 네 가지 영역을 같은 순서로 기록합니다.

1. **학습 개요:** 날짜, 분류, 핵심 키워드, 한 줄 요약
2. **핵심 개념 및 실습:** 무엇을 했는지, 왜 필요한지, 코드와 예상 또는 확인한 결과
3. **검증 및 트러블슈팅:** 실제 오류·해결·검증 범위, 아직 검증하지 않은 부분
4. **복습 체크리스트:** 스스로 설명하고 직접 실행할 구체적인 확인 항목

[새 TIL 작성용 템플릿](TIL_TEMPLATE.md)

## 기록 규칙

- 기존 수업 주제의 폴더에 `YYYY-MM-DD_topic.md`를 추가합니다.
- 같은 날짜의 문서가 있으면 내용을 보존하며 추가하고, 여러 학습 주제는 해당 문서 안에서 구분합니다. 팀 프로젝트는 `Projects/프로젝트명` 아래에 모읍니다.
- GitHub에는 Notion 작성이 완료된 확정본을 반영합니다.
- 코드와 실제 확인 결과를 구분하고, 보충 설명이나 미검증 항목은 명시합니다.
- 공개 저장소에는 연락처·비밀번호·환경 변수 값·비공개 Notion 링크 및 강의 원본 캡처를 넣지 않습니다. 예시 값으로 바꾸고 캡처 설명은 남겼습니다.
- 각 노트는 작성 당시의 학습 기록입니다. 이후 변경된 프로젝트 상태와 구분합니다.

