# 2026-12-14 TIL | Next.js App Router·목록·상세·로딩

## 01. 학습 개요

- **학습일:** 2026-12-14
- **분류:** Frontend/Next.js
- **핵심 키워드:** Next.js, App Router, layout, Link, params, loading, not-found
- **한 줄 요약:** Next.js 프로젝트 생성과 Git 연결, 공통 레이아웃, 게시글 목록·상세 및 로딩·404·좋아요 버튼을 학습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> **커밋 기준 정리 · 2026년 12월 14일**<br>`kant-blog`의 수업 커밋 4개와 터미널 기록을 기준으로 작성했다.<br>강의 영상과 강사님 설명은 아직 반영하지 않았다.

### 상세 학습 순서

1. Next.js 프로젝트 만들기와 Git 연결
2. 첫 커밋: 홈·소개 페이지와 공통 틀
3. 두 번째 커밋: 공통 메뉴, 게시글 목록과 로딩, 없는 주소 처리
4. 중간 점검: 소개 링크가 404 화면으로 이어졌던 이유
5. 세 번째 커밋: 게시글 상세 주소와 `params`
6. 네 번째 커밋: 샘플 목록, 좋아요 버튼, 전역 스타일

### STEP 1. 프로젝트 만들기와 Git 연결

```bash
npx create-next-app@latest kant-blog
cd kant-blog
npm run dev
```

프로젝트를 만들 때 중요한 건 `create-next-app`을 하이픈으로 이어 쓰는 것이다.<br>처음 입력한 `npx create-next app@latest kant-blog`에서는 `npx`가 `create-next`를 실행할 패키지 이름으로 읽어서 `create-next@0.1.4` 설치 확인이 떴다.<br>설치 확인창에서는 `y`를 누르기 전에 내가 실행하려던 패키지 이름이 맞는지 확인한다.

Git에서 폴더에 들어가는 것과 그 폴더가 독립 저장소인 것은 다르다.<br>이 프로젝트 위에는 이미 `04_frontend` Git 저장소가 있었다.<br>`kant-blog` 안에 자체 저장소가 없으면 Git은 상위 저장소를 찾아 사용한다.<br>`git init -b main`은 현재 폴더에 로컬 저장소를 만들고 첫 브랜치 이름을 `main`으로 정한다.<br>`git rev-parse --show-toplevel`로 결과가 `kant-blog`인지 확인하면 어느 저장소에 기록할지 알 수 있다.

- `git init -b main`: 내 컴퓨터에 커밋 기록을 쌓을 저장소를 만든다.
- `gh repo create`: GitHub 쪽에 새 저장소를 만든다.
- `git remote add origin <주소>`: 로컬 저장소에 올릴 목적지를 등록한다.
- `git push -u origin main`: 로컬 `main`의 커밋을 GitHub로 올리고 이후 푸시에 사용할 기본 원격 브랜치를 연결한다.

### STEP 2. 첫 커밋: 홈과 소개 화면 만들기

[첫 커밋 · db8b277](https://github.com/murur/kant-blog/commit/db8b2772ceac4e5e2407e8f33b6b742fa351bd5c)

```txt
app/
├── layout.tsx
├── page.tsx           → /
├── globals.css
└── about/
    └── page.tsx       → /about
```

**페이지마다 주소를 직접 등록하지 않고 폴더 구조로 정했다.**<br>App Router에서 `app/page.tsx`는 루트 주소 `/`에 대응한다.<br>`app/about/page.tsx`는 `about` 폴더의 이름이 URL 한 칸이 되어 `/about`에 대응한다.<br>홈은 `KANT BLG`와 블로그 소개 문장을, 소개 페이지는 `About`을 반환한다.<br>주소에 들어가면 그 주소에 대응하는 `page.tsx`의 화면이 들어오는 구조다.

**공통 바탕과 페이지별 내용을 분리했다.**<br>`app/layout.tsx`에 `<html lang="ko">`와 `<body>`를 두고, `{children}`에 현재 주소의 페이지가 들어오게 했다.<br>따라서 홈에서 소개로 가면 `children`에 들어오는 화면은 달라도 공통 틀은 그대로 쓸 수 있다.<br>`metadata`에는 브라우저 문서 제목 `Kant Blog`와 설명 `Next.js 블로그 실습`을 넣고, `globals.css`는 공통 레이아웃에서 가져왔다.

### STEP 3. 두 번째 커밋: 메뉴와 화면 상태 나누기

[두 번째 커밋 · d5b6723](https://github.com/murur/kant-blog/commit/d5b672337efaf3b7325fd2b0de7dd9efd0959c3e)

#### 3-1. 공통 메뉴를 layout에 두기

`next/link`에서 `Link`를 가져와 홈·글 목록·소개 링크를 추가했다.<br>메뉴를 각 `page.tsx`에 복사하면 항목을 바꿀 때 파일마다 수정해야 한다.<br>이번에는 `layout.tsx`의 `{children}` 앞에 한 번만 넣어서 홈이나 글 목록으로 옮겨도 같은 메뉴를 쓴다.<br>`href`는 이동할 주소다.<br>예를 들어 `<Link href="/posts">글 목록</Link>`은 글 목록이라는 글자를 보여 주고, 클릭하면 `/posts`로 이동한다.

#### 3-2. 글 목록이 준비될 때까지 보여 줄 화면 만들기

```ts
// app/posts/page.tsx
export default async function PostsPage() {
  await new Promise((resolve) => setTimeout(resolve, 2000));
  return <div>게시글 목록</div>;
}
```

`setTimeout(resolve, 2000)`은 약 2초 뒤에 기다림을 끝낸다.<br>`await`가 있기 때문에 그전에는 이 함수가 마지막 JSX를 반환하지 않는다.<br>이 코드는 실제 게시글을 가져오는 게 아니라, 서버가 늦게 응답하는 상황을 흉내 내는 실습이다.

```ts
// app/posts/loading.tsx
export default function LoadingPage() {
  return <p>게시글 불러오는중 ...</p>;
}
```

`loading.tsx`를 `posts` 폴더에 두면 Next.js가 `/posts` 화면이 준비되기 전 대신 보여 줄 화면으로 사용한다.<br>준비가 끝나면 `page.tsx`의 `게시글 목록`으로 바뀐다.<br>로딩 표시가 매번 정확히 2초 보이는 것은 아니다. 빌드에서 미리 렌더링되거나 이동 전에 화면이 이미 준비되면 짧거나 보이지 않을 수 있다. [Next.js 공식 문서: Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)

#### 3-3. 없는 주소에는 별도 화면 보여 주기

`app/not-found.tsx`는 연결되는 페이지가 없을 때 보여 줄 화면이다.<br>이번 커밋에서는 안내 문구를 `없는 페이지 입니다`로 만들었다.<br>`loading.tsx`는 **있는 페이지를 기다릴 때**, `not-found.tsx`는 **주소에 해당하는 페이지가 없을 때** 보여 준다.

### STEP 4. 중간 점검: 두 번째 커밋에서 소개 링크가 404로 이어졌던 이유

> 이 부분은 두 번째 커밋 당시 코드다. 최종 커밋에서는 소개 주소를 `/about`으로 고쳤다.

코드에서 비교해 보니, 소개 페이지 파일은 `app/about/page.tsx`인데 메뉴에서는 `href="/abouts"`로 연결했다.<br>폴더 이름이 `about`이므로 실제 주소는 `/about`이다.<br>끝에 `s`가 붙은 `/abouts`에는 대응되는 파일이 없어서, 두 번째 커밋 당시에는 메뉴에서 소개를 누르면 404 안내가 나오는 구조였다.

```ts
// 수정 후보: 주소를 폴더 이름과 맞추기
<Link href="/about">소개</Link>
```

**다음에 직접 확인할 것**

- 개발 서버에서 `/`에는 홈, `/about`에는 `About`이 나오는지 확인하기.
- 메뉴의 소개 링크로 가는 `/abouts`와 직접 입력한 `/about`을 비교하기.
- `/posts`의 로딩 문구와 최종 목록 문구를 확인하기.

여기까지는 커밋의 파일과 주소를 비교해 확인했다.<br>브라우저 실행이나 빌드는 별도로 검증하지 않았고, 저장소 코드도 수정하지 않았다.

### STEP 5. 세 번째 커밋: 주소 하나로 여러 게시글 상세 화면 만들기

[세 번째 커밋 · a50c29e](https://github.com/murur/kant-blog/commit/a50c29e47d72e4c5e593e8406887c12650f44ab3)

#### 5-1. `[id]` 폴더는 URL에서 바뀌는 한 칸이다

`app/posts/page.tsx`는 목록 주소 `/posts`를 담당한다.<br>그 아래에 `app/posts/[id]/page.tsx`를 만들면 `/posts/1`, `/posts/2`처럼 마지막 값이 다른 주소들을 같은 파일에서 처리할 수 있다.<br>게시글이 늘어날 때마다 `1/page.tsx`, `2/page.tsx`를 따로 만드는 대신, URL에서 넘어온 값을 읽어서 화면을 바꾸는 방식이다.

```ts
export default async function PostsPage({ params }: PageProps<"/posts/[id]">) {
  const { id } = await params;
  return <h1>게시글 번호 {id}</h1>;
}
```

`PageProps<"/posts/[id]">`는 이 페이지의 주소 구조에 맞는 속성 타입을 알려 준다.<br>`params`는 Promise로 전달되므로 `await params`로 값을 꺼낸 다음 `id`만 구조 분해했다.<br>예를 들어 `/posts/2`의 `id`는 숫자 `2`가 아니라 문자열 `"2"`다.<br>이 단계에서는 그 값을 제목으로만 표시했다. [Next.js 공식 문서: Dynamic Segments](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)

#### 5-2. 상세 페이지는 생겼지만 목록 링크는 아직 맞지 않았다

세 번째 커밋에서 목록에 두 링크를 직접 적었는데, 둘 다 `/post/1`이었다.<br>실제 폴더 이름은 복수형인 `posts`라서 `/post/1`은 상세 페이지에 닿지 않는다.<br>주소에 `s`만 붙여도 두 링크가 여전히 같은 글을 가리킨다.<br>이 문제는 다음 커밋에서 게시글별 `id`로 링크를 만들면서 함께 해결했다.

### STEP 6. 네 번째 커밋: 목록 데이터, 좋아요 버튼, 공통 스타일 붙이기

[네 번째 커밋 · 2d241d7](https://github.com/murur/kant-blog/commit/2d241d7a108286039805f378cfc0a42846c9e9bd)

#### 6-1. 목록과 데이터를 분리하고, 글마다 자기 주소로 연결하기

`lib/posts.ts`로 샘플 데이터를 옮기고, `Post` 타입으로 글마다 `id`(숫자), `title`(문자열), `content`(문자열)가 있다는 규칙을 정했다.<br>`getPosts()`는 배열 전체를 돌려준다.<br>목록 화면에 글 제목과 주소를 하나씩 쓰는 대신, 데이터를 한 번 가져와 그 배열을 기준으로 화면을 만든다.<br>샘플 배열에 글을 추가하면 목록 JSX를 따로 복사하지 않아도 `map()`이 그 글의 항목을 만든다.

```ts
const posts = await getPosts();

{posts.length === 0 && <p>게시글이 없습니다.</p>}
<ul>
  {posts.map((post) => (
    <li key={post.id}>
      <Link href={`/posts/${post.id}`}>{post.title}</Link>
    </li>
  ))}
</ul>
```

`key={post.id}`는 React가 각 목록 항목을 구분하는 데 쓰이고, `href`에 들어간 `post.id`는 클릭해서 이동할 주소를 정한다.<br>그래서 샘플의 `React 초보 강의`는 `/posts/1`, `Next.js 학습 시작`은 `/posts/2`로 연결된다.<br>배열이 비어 있으면 로딩 메시지 대신 `게시글이 없습니다.`라는 안내가 나온다. 로딩은 아직 기다리는 상태이고, 빈 목록은 데이터를 확인했지만 결과가 없는 상태다.<br>목록의 인위적인 대기 시간은 2초에서 0.5초로 줄였다.<br>공통 메뉴의 소개 링크도 `/abouts`에서 `/about`으로 고쳐 STEP 4에서 확인한 문제를 해결했다.<br>홈 제목은 최종적으로 `KANT Blog`로 정리했다.

#### 6-2. 서버에서 만드는 상세 화면에 클릭 가능한 버튼 넣기

상세 페이지는 URL에서 `id`를 읽고 제목을 그린다.<br>좋아요는 클릭할 때마다 숫자를 기억하고 화면을 바꿔야 해서, 버튼만 `components/LikeButton.tsx`로 분리하고 파일 맨 위에 `"use client"`를 붙였다.<br>상세 페이지 전체를 클라이언트 컴포넌트로 바꾸지 않고, 클릭과 상태가 필요한 부분에만 적용한 구조다. [Next.js 공식 문서: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)

```ts
"use client";

import { useState } from "react";

export default function LikeButton() {
  const [likes, setLikes] = useState(0);
  return <button onClick={() => setLikes(likes + 1)}>👍{likes}</button>;
}
```

처음에는 `likes`가 0이다.<br>클릭하면 `setLikes(likes + 1)`이 다음 값을 저장하고, 화면의 버튼 숫자가 바뀐다.<br>이 숫자는 버튼의 상태일 뿐이다. DB나 브라우저 저장소에 저장하지 않으므로 페이지를 새로고침하면 0에서 다시 시작한다.

#### 6-3. 사이트 전체에 적용할 스타일을 한 곳에 두기

`layout.tsx`가 이미 `globals.css`를 읽고 있으므로 각 페이지를 고치는 대신 전역 스타일의 `body`를 바꿨다.

```css
@import "tailwindcss";

@layer base {
  body {
    @apply bg-amber-50 m-4 text-[1rem];
  }
}
```

`@layer base`에 페이지 공통 기본 스타일을 두고, `@apply`로 Tailwind 유틸리티를 CSS 규칙 안에서 사용했다.<br>이 설정은 연한 호박색 배경, 바깥 여백, `1rem` 기본 글자 크기를 전체 화면에 적용한다.<br>기존에 있던 시스템 다크 모드 배경색 규칙은 이 커밋에서 제거했다. [Tailwind CSS 공식 문서: Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)

#### 코드 기준으로 확인한 현재 범위

- 목록은 `lib/posts.ts`의 샘플 배열에서 제목과 링크를 만든다. 실제 DB 연결은 없다.
- `getPost(id: number)`는 일치하는 글을 `find()`로 찾도록 정의돼 있지만, 상세 페이지에서 아직 호출하지 않는다. 그래서 상세에는 글 본문이 아니라 URL에서 받은 번호와 좋아요 버튼만 표시된다.
- `/posts/999` 같은 주소도 `[id]` 패턴에 들어온다. 현재 코드는 해당 번호의 글이 실제로 있는지 확인하지 않으므로, 없는 글 번호라고 해서 자동으로 404가 되지는 않는다.
- GitHub 커밋으로 파일 경로와 코드 흐름을 확인했다. 브라우저 동작과 빌드는 별도로 검증하지 않았고, 강의 영상은 아직 반영하지 않았다.

## 03. 검증 및 트러블슈팅

원문은 커밋 기준이며 DB 연결과 브라우저·빌드 검증은 미확인이다. 없는 숫자 ID가 경로 패턴과 일치하는 문제를 실제 notFound 조건과 구분한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] app 폴더의 page.tsx와 layout.tsx가 각각 어떤 역할인지 설명한다.
- [ ] [id]에서 await params로 번호를 받아 링크와 상세를 연결한다.
- [ ] 존재하지 않는 주소와 존재하지 않는 게시글 ID의 404 처리를 비교한다.
