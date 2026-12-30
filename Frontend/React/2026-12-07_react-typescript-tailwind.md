# 2026-12-07 TIL | React·TypeScript·Tailwind 입문

## 01. 학습 개요

- **학습일:** 2026-12-07
- **분류:** Frontend/React
- **핵심 키워드:** npm, Day.js, React, TypeScript, props, Tailwind
- **한 줄 요약:** Vite 기반 React·TypeScript 프로젝트를 만들고 카페 메뉴 카드와 장바구니 UI의 초기 구조를 구성했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> 2026년 12월 7일 오후 3시 무렵까지 저장된 VS Code 실습 코드와 Git 기록을 기준으로 정리했다.

### 1. 학습 목표

- npm으로 패키지를 설치하고, 직접 실행하는 명령과 `package.json`의 스크립트를 구분한다.
- Vite로 React·TypeScript 앱을 실행하고 Tailwind CSS를 연결한다.
- 카페 메뉴 데이터의 타입을 정의하고, 반복되는 화면을 `MenuCard` 컴포넌트로 분리한다.

### 2. 실습 환경 확인: Node.js와 npm

`nvm`은 프로젝트에 맞는 Node.js 버전을 골라 쓰기 위한 도구다. 먼저 같은 터미널에서 `node -v`와 `npm -v`로 현재 버전을 확인한다. 실습 파일을 확인한 맥에서는 각각 `v26.14.0`, `11.21.3`이 나왔다.

- `nvm ls`: 설치된 Node.js 버전 확인
- `nvm use 24`: 24가 설치되어 있다면 **현재 터미널**에서 해당 버전으로 전환
- `nvm alias default 'lts/*'`: nvm이 로드되는 새 셸의 기본 선택을 LTS 계열로 지정

macOS에서 설치 후에도 `nvm` 명령이 안 보이면, 재설치하기 전에 새 zsh가 설치 방식에 맞는 `nvm.sh`를 불러오는지 확인한다. 다른 컴퓨터의 설치 경로를 그대로 쓰거나 설정을 여러 번 추가할 필요는 없다. [nvm 공식 문서](https://github.com/nvm-sh/nvm)

### 3. npm과 Day.js 실습

`npm-practice/index.mjs`에서 설치한 `dayjs`를 불러와 오늘 날짜를 출력했다. `.mjs` 파일에서는 `import` 문법을 사용할 수 있다.

```javascript
import dayjs from "dayjs";

console.log("오늘은", dayjs().format("YYYY년 MM월 DD일"));
```

`node index.mjs`로 실행했을 때 `오늘은 2026년 12월 07일`이 출력됐다. Git 기록에는 설치된 의존성 폴더도 포함되어 있었다. 복습할 때는 보통 `package.json`과 `package-lock.json`을 추적하고, `node_modules/`는 설치로 다시 만들 수 있으므로 제외한다.

`npm init -y`는 기본값으로 프로젝트 설정 파일을 만들고, `npm install dayjs`는 날짜 실습에 쓸 패키지를 설치한다. 이미 잠금 파일이 있는 기존 프로젝트에서 같은 의존성을 다시 설치할 때는 `npm ci`를 사용할 수 있다. 이 명령은 기존 `node_modules`를 교체하므로 프로젝트 폴더를 먼저 확인한다. [npm ci 문서](https://docs.npmjs.com/cli/v11/commands/npm-ci/)

### 4. 화면이 뜨기까지: Vite와 React

새 프로젝트를 만드는 명령과 이미 만든 프로젝트를 다시 여는 명령을 구분한다. 아래 첫 줄은 **새 폴더를 처음 만들 때만** 쓰는 복습용 명령이다.

```bash
npm create vite@latest kant-cafe -- --template react-ts

# 이미 만든 프로젝트에서 이어서 작업할 때
cd kant-cafe
npm run dev
```

`react-ts` 템플릿은 React와 TypeScript용 기본 구조를 만들어 준다. 개발 서버가 보여주는 로컬 주소를 열고, `App.tsx`의 반환 부분을 수정해 반영되는지 확인한다. 내 첫 실습 커밋에서는 기본 화면을 간단한 자기소개 JSX로 바꾼 뒤 카페 메뉴 화면으로 넘어갔다. [Vite 시작하기](https://vite.dev/guide/)

**개발 서버와 빌드는 역할이 다르다.** 이 프로젝트의 `npm run build`는 `tsc -b && vite build`다. 앞 단계가 TypeScript 프로젝트를 검사하고, 통과해야 뒷 단계가 배포용 파일을 만든다. 그래서 개발 서버가 떠 있어도 별도 타입 검사에서는 오류가 날 수 있다. [Vite의 TypeScript 처리](https://vite.dev/guide/features.html#typescript)

#### Tailwind 연결과 화면 배치

| 파일 | 역할 |
| --- | --- |
| `index.html` | React가 화면을 그릴 `<div id="root">` 제공 |
| `src/main.tsx` | `createRoot(...).render(...)`로 `App`을 연결하고 `index.css`를 불러옴 |
| `vite.config.ts` | `react()`와 `tailwindcss()` 플러그인 등록 |
| `src/index.css` | `@import "tailwindcss";`로 Tailwind CSS 불러오기 |

`kant-cafe`에서는 `npm run dev`로 개발 서버를 실행한다. 화면 코드는 `className`에 Tailwind 클래스를 지정한다. 메뉴 카드는 작은 화면에서 한 열, `sm`부터 두 열이다. 큰 화면에서는 본문을 세 칸으로 나눠 메뉴 영역이 두 칸, 장바구니가 한 칸을 차지하도록 작성했다.

설치에 쓰는 패키지는 `tailwindcss`와 `@tailwindcss/vite`다. 이번 코드에서는 `main.tsx`가 `index.css`를 불러오고, 각 JSX 요소가 `className`으로 유틸리티를 적용한다. 초기의 `App.css` 파일은 내 저장소에 남아 있지만, 현재 `App.tsx`에서는 더 이상 불러오지 않는다.

### 5. TypeScript로 메뉴 데이터 구조 정하기

```ts
export type Category = "coffee" | "tea" | "icecream";

export type Menu = {
  id: number;
  name: string;
  price: number;
  category: Category;
};

export type CartItem = {
  menu: Menu;
  quantity: number;
};
```

`Category`는 허용할 문자열을 세 가지로 제한하는 유니온 타입이다. `data.ts`의 `menus: Menu[]`에는 아메리카노(3,000원), 카페라떼(4,500원), 레몬티(4,000원)가 들어 있다. 별도 `practice.ts`에서는 `number[]`와 함수 매개변수·반환값 타입을 연습했다. 수량을 2에서 3으로 늘리므로 `total(3000, 3)`의 계산 결과는 9,000원이다.

### 6. 메뉴 카드를 컴포넌트로 분리

`App.tsx`에서 메뉴 카드의 마크업을 `MenuCard.tsx`로 분리하고 `<MenuCard />`를 세 번 사용했다. 파일을 분리하니 카드 모양은 한 곳에서 수정할 수 있다. JSX에서는 `{name}`으로 변수 값을 화면에 넣는다.

**현재 구현 범위:** 카드 컴포넌트 내부에 이름과 가격이 고정되어 있어서 코드상 세 카드 모두 ‘아메리카노 / 3,000원’을 표시한다. `menus` 배열은 아직 화면에 연결되지 않았고, ‘담기’ 버튼도 장바구니 상태를 바꾸지 않는다.

`MenuCard.tsx`에서 컴포넌트를 `export default`로 내보내고, `App.tsx`에서는 중괄호 없이 `import MenuCard from "./MenuCard"`로 가져온다. 내 `menus` 데이터의 ID는 1·2·3으로 서로 다르다. 나중에 배열을 카드 목록으로 연결할 때 이 ID를 항목을 구분하는 키로 쓸 수 있다.

### 7. 오류 재현과 수정 방향

| 확인 항목 | 재현 결과 | 수정 방향 |
| --- | --- | --- |
| `npm-practice`에서 `npm start` | `node.index.mjs: command not found` | 스크립트 값을 `node index.mjs`로 변경. 직접 실행은 정상 확인 |
| `kant-cafe`에서 `npm run lint` | 종료 코드 0. `practice.ts`의 `name`, `size` 미사용 경고 2개 | 연습용 값을 실제로 출력하거나 불필요한 선언을 제거 |
| TypeScript 검사 | 같은 두 변수에서 `TS6133` 발생 | `noUnusedLocals` 설정에 맞춰 수정한 뒤 재검사 |

위 오류는 저장된 코드에서 재현한 내용이다. 수정 방향만 기록했으며 원본 코드는 변경하지 않았다.

### 8. 다음 복습

1. `MenuCard`에 메뉴 하나를 전달해 이름과 가격이 카드마다 다르게 나오도록 연결해 보기.
2. 화면에 메뉴가 잘 표시된 뒤 장바구니 버튼을 연결하고, 같은 메뉴를 다시 담았을 때 수량이 어떻게 변하는지 확인하기.

**참고 노트:** 다른 수강생의 참고 노트는 다룬 주제를 확인하는 데만 사용했다. 실습 내용과 실행 결과는 내 VS Code 파일과 Git 기록을 기준으로 작성했다.

**자료:** VS Code의 `kant-cafe`·`npm-practice` 실습 파일과 Git 커밋 `def99d9`, `50331cb`, `d2173aa`, `252b204`.

## 03. 검증 및 트러블슈팅

당시 VS Code 실습 및 커밋으로 확인한 기록이다. 카드 표시와 실제 장바구니 로직을 구분한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 프로젝트 폴더에서 npm 명령으로 개발 서버를 실행한다.
- [ ] 메뉴 카드 컴포넌트에 이름·가격 props를 전달한다.
- [ ] Tailwind 클래스 조합으로 제목·가격·카드 여백을 직접 조정한다.
