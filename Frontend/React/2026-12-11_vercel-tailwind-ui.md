# 2026-12-11 TIL | Vercel 배포와 Tailwind CSS UI

## 01. 학습 개요

- **학습일:** 2026-12-11
- **분류:** Frontend/React
- **핵심 키워드:** Vite build, Vercel, fallback, Tailwind, badge
- **한 줄 요약:** 카페의 정적 JSON 대체 경로와 Vercel 배포 준비, 공지·버튼·배지·카드 디자인을 실습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> **수업일: 2026년 12월 11일**<br>강의 영상에서 배포·UI 실습 화면과 주요 구간의 강사님 설명을 함께 확인했다. 음성은 확인한 구간의 요지를 풀어 썼고, 화면의 코드로 덧붙인 설명은 구분했다. Vercel 배포 성공은 강사님 시연에서 확인한 결과다. 내 계정에 직접 배포했다는 뜻은 아니다.

### 상세 학습 순서

1. 배포 환경에서도 카페 메뉴가 나오게 준비하기
2. 개발 서버와 빌드 결과를 따로 확인하기
3. GitHub 저장소를 Vercel에 연결해서 배포하기
4. 별도 `kant-ui` 프로젝트에 Tailwind 연결하기
5. 공지·버튼·배지·메뉴 카드 만들기
6. 복습할 때 직접 확인할 것

### STEP 1. 배포 환경에서도 카페 메뉴가 나오게 준비하기

**한 일.** `kant-cafe`의 메뉴 요청에서 먼저 `/api/menus.json`을 호출하고, 실패한 경우 `/menus.json`을 요청하도록 했다. 대체 메뉴 파일은 `public/menus.json`에 두었다.

**왜 이렇게 했나.** 로컬에서는 Vite가 `/api` 요청을 파이썬 서버로 넘길 수 있다. 하지만 프론트엔드 파일만 Vercel에 배포하면 개발 중에 켜 둔 파이썬 서버가 함께 올라가지는 않는다. API가 없는 환경에서도 카페 화면에서 메뉴 목록까지 볼 수 있도록, 배포할 파일에 읽기용 JSON을 넣었다.

```txt
먼저 /api/menus.json 요청
→ 성공: 응답 JSON을 메뉴 상태에 넣음
→ 실패: /menus.json을 다시 요청해 배포 파일에 포함된 메뉴를 사용
```

**강사님 설명.** JSON을 준비한 뒤 `App.tsx`로 돌아가 대체 파일도 `await fetch()`로 요청했다. `cache: "no-store"`는 브라우저에 이미 저장된 캐시 응답에 기대지 않고 다시 요청하도록 넣었다고 설명했다. Network에서는 HTML·JS·CSS가 차례로 로드되고 메뉴 요청이 이어지는 과정을 보여 줬다. 첫 메뉴 요청이 실패하더라도 예외 처리로 `public`의 JSON을 가져온다는 점이 핵심이었다.

**코드 보고 보충한 설명.** 브라우저 주소는 `/public/menus.json`이 아니라 `/menus.json`이다. Vite가 빌드할 때 `public` 아래 파일을 결과 폴더 루트에 복사하기 때문이다. `fetch()`는 HTTP 404·502 응답만으로 항상 예외를 던지는 건 아니라서, 영상 코드처럼 `res.ok`가 거짓이면 직접 예외를 던져 `catch`의 대체 요청으로 넘어가게 한다. [Vite 공식 문서: Public 디렉터리](https://vite.dev/guide/assets.html#the-public-directory)

### STEP 2. 개발 서버와 빌드 결과를 따로 확인하기

영상에서는 개발 서버에 카페 화면이 떠 있어도, 타입 검사를 하는 빌드에서는 처음에 **세 파일에서 오류 다섯 개**가 나왔다. 결과 목록에 `practice.ts`, `App.tsx`, `MenuCard.tsx`가 표시됐다. 개발 화면을 한 번 열어 본 것만으로는 배포할 파일을 만들 수 있는지 판단할 수 없다는 사례다.

**강사님 설명.** `tsconfig.app.json`의 `include`를 열어 어느 파일이 검사 대상인지 확인했다. `src` 안의 파일과 프로젝트 루트에 따로 둔 `practice.ts`는 위치가 다르므로, 연습 파일까지 검사하려면 설정이 그 파일을 포함하는지 봐야 한다. 이날은 루트의 실습 파일을 삭제한 뒤 `include`에서도 그 항목을 빼서 `src` 중심으로 돌렸다. 다시 빌드했을 때는 `MenuCard.tsx`에 사용하지 않는 `useToggle` 관련 항목이 남아 있어, 그것도 지우고 재시도했다. 오류가 줄어들어도 새로 나온 메시지에 맞춰 다음 파일을 확인하는 흐름이었다.

```bash
npm run dev
npm run build
npm run preview
```

- `dev`: 코드를 수정하면서 보는 개발 서버다. 영상에서는 `localhost:5173`을 사용했다.
- `build`: 배포용 결과물을 만든다. 성공 후 `dist` 아래에 `index.html`, 묶인 JS·CSS, 복사된 `menus.json`이 보였다.
- `preview`: 이미 만든 `dist`를 로컬에서 열어 본다. 영상에서는 `localhost:4173`에서 확인했다. 실제 배포 주소를 만드는 명령은 아니다. [Vite 공식 문서: 빌드·미리보기](https://vite.dev/guide/static-deploy.html)

**Network에서 확인한 결과.** 파일 이름이 모두 `menus.json`으로 보였지만 첫 요청은 **502**, 다음 요청은 **200**이었다. 코드와 함께 보면 API 요청은 실패했지만, 다른 경로에 있는 정적 JSON을 다시 읽는 데 성공한 것이다. 화면에 메뉴가 보인다고 첫 API까지 성공했다고 판단하면 안 된다. Network에서 각 요청을 클릭해 **전체 URL과 상태 코드**를 같이 확인한다.

> 강의 화면 캡처: 01-Vite-preview (공개 저장소에서는 이미지 제외. 위의 설명과 코드는 유지.)

### STEP 3. GitHub 저장소를 Vercel에 연결해서 배포하기

**한 일.** 강사님은 GitHub에 실습용 저장소를 준비한 뒤, Vercel의 New Project 화면에서 GitHub 저장소의 `main`을 가져왔다. Application Preset이 **Vite**인 것을 확인했고, 배포가 끝난 뒤 **Deployed to Production** 화면과 카페 미리보기가 나타났다.

**왜 GitHub부터 연결하나.** 로컬 코드가 GitHub에 올라가 있어야 Vercel이 어떤 프로젝트와 브랜치를 가져와 빌드할지 알 수 있다. `git remote add origin`은 로컬 Git에 목적지를 등록하는 단계이고, `git push`가 실제 코드를 올리는 단계다. Vercel에서 그 저장소를 가져오는 것은 다시 별도 단계다.

**강사님 설명.** Vercel의 New Project 목록에 저장소가 보이지 않으면 먼저 GitHub에 `push`가 됐는지 확인하라고 했다. 시연에서는 Vite가 자동으로 잡혀 있었고 Root Directory와 Build and Output Settings는 그대로 두고 배포했다. 공개되면 안 되는 API 키는 저장소에 적지 않고 필요한 경우 Vercel의 Environment Variables에서 관리한다고 설명했다. 이번 실습에서 실제 키를 설정한 것은 아니다.

**코드 보고 보충한 설명.** 단일 Vite 프로젝트라면 `package.json`이 프로젝트 루트에 있지만, 저장소 안의 하위 폴더에 앱이 있다면 Root Directory를 그 폴더로 지정해야 한다. 배포 성공 후에는 배포 사이트에서 직접 네트워크 요청도 확인한다. 이번 시연으로 확인한 것은 카페 **프론트엔드 배포**이지, 파이썬 API나 주문 DB의 배포가 아니다. [Vercel 공식 문서: Vite 프로젝트 배포](https://vercel.com/docs/frameworks/frontend/vite)

### STEP 4. 별도 `kant-ui` 프로젝트에 Tailwind 연결하기

배포를 끝낸 `kant-cafe`와 별개로, 화면 구성 연습은 `kant-ui`라는 새 Vite 프로젝트에서 진행했다. 배포용 앱을 바꾸지 않고 클래스가 화면에 어떻게 적용되는지 하나씩 볼 수 있는 구조다.

```bash
npm create vite@latest kant-ui -- --template react-ts
cd kant-ui
npm install tailwindcss @tailwindcss/vite
```

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

```css
/* src/index.css */
@import "tailwindcss";
```

Vite 설정은 Tailwind의 빌드 처리를 연결하고, `index.css`는 실제 스타일을 불러오는 입구가 된다. 둘을 연결한 뒤 `App.tsx`에서 `className`을 넣어 결과를 봤다. 영상의 Tailwind CSS IntelliSense는 클래스 이름을 제안해 주는 VS Code 확장이다. 확장이 보인다고 프로젝트에 Tailwind가 연결된 것은 아니므로, 설정과 실제 화면을 따로 확인한다. [Tailwind CSS 공식 문서: Vite 설치](https://tailwindcss.com/docs/installation/using-vite)

> 강의 화면 캡처: 04-Tailwind-Vite-config (공개 저장소에서는 이미지 제외. 위의 설명과 코드는 유지.)

### STEP 5. 공지·버튼·배지·메뉴 카드 만들기

#### 5-1. 클래스 이름을 읽고 제목과 설명의 차이를 만들기

화면에 적어 둔 예시는 `p-4`처럼 속성과 값을 묶은 것, `bg-blue-500`처럼 속성·색·단계를 묶은 것, `hover:bg-blue-900`처럼 조건을 앞에 붙인 것이었다. `hover:` 뒤의 색은 마우스가 올라왔을 때만 적용된다.

```ts
<div className="space-y-3">
  <p className="text-sm font-semibold text-indigo-500">KANT CAFE</p>
  <h1 className="text-3xl font-bold">오늘의 커피</h1>
  <p className="text-amber-600">최고급 블루마운틴 원두 사용</p>
</div>
```

`text-3xl font-bold`로 제목을 가장 크게 보이게 하고, 작은 브랜드 문구와 설명은 글자 크기와 색으로 구별했다. `space-y-3`는 세 문장 각각에 여백을 적지 않아도 자식 사이의 세로 간격을 일정하게 만든다.

#### 5-2. 버튼의 실제 상태와 보이는 상태 구분하기

공지사항은 테두리와 내부 여백으로 본문에서 구분했다. 강사님은 테두리 색과 모서리 둥글기, 화면에 맞는 최대 너비부터 잡았다. 실제로 버튼에 `rounded-md`와 `rounded-lg`를 바꿔 보면서 곡률 차이도 화면에서 조정했다. 버튼 묶음은 `flex flex-wrap gap-2 mt-3`으로 배치했다. `gap-2`는 버튼 사이 여백이고, `flex-wrap`은 한 줄에 들어갈 자리가 없을 때 다음 줄로 넘긴다.

`주문하기`는 일반 버튼이고, `품절`에는 실제 HTML 속성인 `disabled`를 붙였다. `disabled:`로 시작하는 Tailwind 클래스는 비활성 상태가 어떻게 **보일지** 정하고, 클릭을 막는 역할은 `disabled` 속성이 한다. 흐린 색만 적용하면 버튼 기능까지 막히는 것은 아니다.

**강사님 설명.** 품절이면 `disabled`를 붙이고, 다시 판매할 수 있게 되면 그 속성을 빼는 방식으로 설명했다. 버튼 사이 `gap`을 크게 바꿔 보면서 버튼 자체의 크기가 아니라 **버튼 사이 거리**가 늘어나는 것도 비교했다. 여기서는 실제 주문을 처리하지 않고 버튼 모양과 상태를 실습했다.

#### 5-3. 배지와 Flex 정렬, 카드의 역할 나누기

- **상태 배지:** 판매중·인기메뉴·품절메뉴를 서로 다른 배경색과 글자로 구분했다. `rounded-full`은 배지를 둥글게 만들고 `px-3 py-1`은 문구 주위에 여백을 만든다. 색만 달라지는 대신 문구도 달라서 상태를 읽을 수 있다.
- **가격 한 줄:** `flex items-center justify-between`으로 왼쪽 메뉴 쪽과 오른쪽 가격을 벌렸다. 가로 방향 Flex에서 `items-center`는 세로 가운데 맞춤이고, `justify-between`은 양 끝 배치다.
- **아메리카노 카드:** `article`로 영역을 묶고, 위에는 `grid aspect-video place-items-center`로 커피 이미지 자리를 만들었다. `aspect-video`가 16:9 비율을 잡고 `place-items-center`가 커피 아이콘을 중앙에 놓는다. 아래 제목 영역에는 `p-5`로 안쪽 여백을 줬다. 카드의 `max-w-sm`은 최대 너비를 제한하고, `overflow-hidden`은 둥근 테두리 밖으로 배경이 삐져나오지 않게 한다.

**강사님 설명.** 가격 줄에서는 커피 쪽과 가격 쪽을 서로 다른 방향으로 놓아야 한다고 짚고 Flex를 적용했다. 카드에서는 제목 아래쪽으로 내용이 붙지 않게 `space-y-3`으로 세로 간격을 만들고, `p-5`로 카드 가장자리에서 내용까지 여백을 뒀다. 간격을 어디에 만들고 싶은지에 따라 두 클래스를 다르게 고른다.

> 강의 화면 캡처: 03-Tailwind-components (공개 저장소에서는 이미지 제외. 위의 설명과 코드는 유지.)

### STEP 6. 복습할 때 직접 확인할 것

1. `npm run build`가 통과하고 `dist/menus.json`이 생기는지 본다.
2. 파이썬 서버를 쓰지 않는 상태에서 정적 `/menus.json` 요청이 성공하고 메뉴가 표시되는지 본다.
3. Vercel에서 배포할 저장소·브랜치·루트 폴더가 맞는지 확인하고, 배포 주소에서도 직접 새로고침해 본다.
4. UI에서는 화면 너비를 줄여 버튼이 줄바꿈되는지 보고, `disabled`가 있는 버튼과 없는 버튼을 눌러 차이를 확인한다.

정리하면, **배포 실습은 개발 서버 밖에서도 앱이 작동하게 만드는 과정**이었고, **Tailwind 실습은 제목·상태·버튼·카드의 역할을 화면에서 구분하는 과정**이었다.

## 03. 검증 및 트러블슈팅

배포 성공 화면은 강사 시연과 사용자 실제 배포를 구분한다. 강의 캡처는 Notion 안에 유지하고 공개 GitHub에는 포함하지 않는다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] npm run build의 결과물과 개발 서버 동작을 구분한다.
- [ ] 정적 메뉴 JSON이 배포 폴더에 포함되는지 확인한다.
- [ ] 버튼 disabled, 컬러 상태, 반응형 카드가 실제로 의도대로 보이는지 확인한다.
