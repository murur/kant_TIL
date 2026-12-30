# 2026-12-15 TIL | Next.js Server Action·폼과 PostgreSQL 연결

## 01. 학습 개요

- **학습일:** 2026-12-15
- **분류:** Frontend/Next.js
- **핵심 키워드:** FormData, Server Action, useActionState, pg Pool, API
- **한 줄 요약:** 글 작성 폼과 서버 응답을 연결하며 PostgreSQL 접속 확인 API를 만들었다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> **2026년 12월 15일 · 커밋 기준 1차 정리**<br>어제 마지막 커밋 `2d241d7`을 기준으로, 오늘 `kant-blog`에 추가하거나 수정한 두 커밋만 정리했다.<br>강의 영상은 반영하지 않았고 브라우저 실행이나 실제 DB 접속은 검증하지 않았다.

### 상세 학습 순서

1. 소개 이미지와 글 작성 페이지 추가
2. 폼 데이터를 서버로 보내고 응답을 화면에 표시
3. 게시글 오류 화면과 일반 404의 차이
4. PostgreSQL 연결 준비와 `/api/db-check`
5. 재현 순서와 다음에 확인할 점

### STEP 1. 소개 이미지와 글 작성 페이지 추가

[첫 번째 커밋 · f69c6d9 · Next.js 기초3](https://github.com/murur/kant-blog/commit/f69c6d932c01b421d1003a29608c0865257f0b96)

**소개 화면.** 어제의 `About` 한 줄을 `블로그 소개` 문구와 `next/image`의 `Image` 컴포넌트로 바꿨다.<br>처음에는 `public/images/mainimage.jpg`를 올리고 JSX에서 `/images/mainimage.jpg`를 사용했다.<br>`public`은 브라우저 주소에 쓰지 않는다.<br>`width={200}`, `height={160}`은 이미지의 크기 비율을 알려 주고, `alt`는 화면을 읽는 도구나 이미지가 보이지 않는 상황에서 이미지의 의미를 전달한다.<br>`loading="eager"`는 이미지 로딩을 미루지 않게 하려는 설정이다. [Next.js 공식 문서: Image](https://nextjs.org/docs/app/api-reference/components/image)

**공통 상단 메뉴.** `app/posts/new/page.tsx`에 글 작성 화면을 만들고 공통 메뉴에 `/posts/new` 링크를 넣었다.<br>페이지는 제목과 `<PostForm action={createPost} />`를 렌더링한다.<br>공통 레이아웃에서 브라우저 탭 제목을 `process.env.BLOG_NAME || "KANT Blog"`로 바꿨다.<br>이 값은 탭 제목을 정하는 메타데이터다. 홈의 큰 제목을 바꾸는 코드는 아니다.<br>전역 CSS import도 `@/app/globals.css`로 바꿨는데, 여기서 `@/`는 프로젝트 루트 기준으로 파일 경로를 쓰는 별칭이다.

### STEP 2. 폼 제출에서 서버 응답까지 연결

#### 2-1. 입력란의 `name`이 서버에서 읽을 키가 된다

제목 입력란에 `name="title"`, 내용 칸에 `name="content"`를 넣었다.<br>폼이 제출되면 이 이름을 키로 쓰는 `FormData`가 서버로 넘어간다.<br>입력란과 서버가 다른 이름을 쓰면 보이는 화면에 값이 있어도 서버에서는 그 값을 찾을 수 없다.

```ts
const [state, formAction, pending] = useActionState(action, "");

return (
  <form action={formAction} className="post-form">
    <label>제목 <input name="title" required /></label>
    <label>내용 <textarea name="content" required /></label>
    <button type="submit" disabled={pending}>
      {pending ? "저장 중 ..." : "저장"}
    </button>
    <p>{state}</p>
  </form>
);
```

- `state`: 서버가 마지막으로 반환한 문구다. 초기값은 빈 문자열이라 처음에는 안내가 없다.
- `formAction`: `<form action={...}>`에 연결하는 제출 함수다.
- `pending`: 응답을 기다리는 동안 버튼 글자를 바꾸고 버튼을 비활성화해, 같은 화면에서 연달아 누르는 걸 막는다.

`PostForm.tsx`에는 `"use client"`가 있어 이 훅으로 화면 상태를 관리한다.<br>반대로 `app/posts/action.ts`의 `"use server"`는 `createPost`가 서버에서 실행되도록 한다.<br>글 작성 페이지는 클라이언트 폼과 서버 함수를 연결하는 역할만 한다. [React 공식 문서: useActionState](https://react.dev/reference/react/useActionState)

#### 2-2. 서버는 값 검사를 하고 화면에 보여 줄 문구를 돌려준다

```ts
export async function createPost(
  _prev: string,
  formData: FormData,
): Promise<string> {
  await new Promise<void>((resolve) => setTimeout(resolve, 2000));

  const title = String(formData.get("title")).trim();
  const content = String(formData.get("content") || "").trim();

  if (!title || !content) return "제목과 내용을 입력하세요.";

  console.log(title, content);
  return "서버전송 완료";
}
```

첫 번째 인자 `_prev`는 이전 응답 문구다. 이번 함수에서는 안 쓰고 두 번째 인자 `formData`만 사용한다.<br>`required`는 브라우저에서 빈 입력을 먼저 막고, 서버의 `trim()`은 공백만 입력한 경우도 걸러낸다.<br>2초 지연은 저장 중 화면을 실습하기 위한 코드다.<br>정상 입력을 보내면 서버 로그에 제목과 내용을 출력한 뒤 `서버전송 완료`를 반환한다.<br>**아직 DB에 INSERT하지 않으므로 성공 문구가 떠도 새 게시글이 저장되거나 목록에 추가되는 것은 아니다.**

**코드 보고 보충한 설명.** 제목 키가 아예 빠졌을 때 `String(null)`은 빈 문자열이 아니라 `"null"`이 된다.<br>서버 검증을 보완하려면 제목도 `String(formData.get("title") ?? "").trim()`처럼 기본값을 준다.<br>이 코드는 수정 제안이며 오늘 커밋에는 없다.

#### 2-3. 글 작성 폼에만 적용할 스타일 묶기

`globals.css`의 `@layer components`에 `.post-form` 스타일을 추가했다.<br>폼과 라벨을 세로로 정렬하고, 제목·내용 칸은 `w-full`로 컨테이너 너비를 채우게 했다.<br>버튼에만 `self-start`를 줘서 입력란처럼 가로 전체로 늘어나지 않도록 했다.<br>같은 폼에서 테두리, 둥근 모서리, 여백을 반복해 적는 대신 `.post-form` 아래에서 묶어 적용한다.

### STEP 3. 게시글 구역에서 오류가 나면 별도 화면 보여 주기

`app/posts/error.tsx`를 새로 만들고 `오류가 발생했습니다.`와 홈 링크를 넣었다.<br>어제의 `not-found.tsx`가 없는 주소 등에 대한 안내라면, 오늘의 `error.tsx`는 `posts` 구역 하위 화면 렌더링 중 예외가 발생했을 때 쓰는 오류 화면이다.<br>상세 페이지에 추가한 `id === "500"` 테스트는 **주석 상태**라서, 현재 커밋에서 `/posts/500`으로 들어가는 것만으로 오류 화면이 뜨지는 않는다.<br>`<>...</>`는 두 요소를 묶되 화면에 별도의 감싸는 DOM 요소를 추가하지 않는 React Fragment다. [Next.js 공식 문서: error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error)

### STEP 4. PostgreSQL 연결 준비와 확인용 API 만들기

[두 번째 커밋 · 3713778 · Next.js 기초4](https://github.com/murur/kant-blog/commit/371377863899dab5eca9c62bc0a27b18a31624f8)

#### 4-1. DB 연결 설정을 `lib/db.ts`에 모으기

`pg`의 `Pool`로 DB 연결을 만들고 재사용하는 부분을 별도 파일로 뺐다.<br>쿼리마다 새 연결 설정을 반복해서 만들 필요가 없다.<br>최대 연결 수는 5개, 연결을 기다리는 제한은 10초로 설정했다.<br>`server-only`는 이 모듈을 클라이언트 코드에서 불러오는 실수를 막기 위한 것이다.<br>DB 연결 문자열과 인증서 경로는 `DATABASE_URL`, `DATABASE_CA_PATH` 환경 변수에서 읽는다.<br>`certs/supabase-ca.crt`는 서버의 TLS 인증서를 검증하는 CA 파일이다. DB 비밀번호를 담는 파일이 아니다.<br>연결 문자열과 비밀번호는 공개 Git에 적지 않고 환경 변수로 관리한다.

#### 4-2. 브라우저에서 DB 응답을 확인할 작은 경로 추가

```ts
import { connection } from "next/server";
import { pool } from "@/lib/db";

export async function GET() {
  await connection();
  const result = await pool.query("SELECT NOW() AS now");
  return Response.json(result.rows[0]);
}
```

`app/api/db-check/route.ts`는 페이지 UI가 아닌 HTTP 요청에 응답하는 파일이다.<br>`/api/db-check`에 GET 요청을 보내면 DB의 현재 시각을 조회하고 첫 행을 JSON으로 반환한다.<br>`await connection()`은 아래 쿼리가 빌드 시점에 미리 실행되는 대신 실제 요청을 기다리게 한다.<br>다만 `lib/db.ts`의 인증서 읽기는 모듈의 최상단에서 실행된다. 환경 변수가 없거나 파일 경로가 틀리면 쿼리가 시작되기 전에도 오류가 날 수 있다.<br>이 API는 **연결 확인용**이라 데이터를 쓰지 않으며, 위 글 작성 폼과도 아직 연결되지 않았다. [Next.js 공식 문서: connection](https://nextjs.org/docs/app/api-reference/functions/connection)

### STEP 5. 재현 순서와 다음에 확인할 점

1. **글 작성:** `/posts/new`에서 제목과 내용을 보내고, 버튼이 `저장 중 ...`으로 바뀐 뒤 메시지가 나오는지 본다. 이때 게시글 목록은 그대로인 게 현재 코드에 맞는 결과다.
2. **DB 확인:** 올바른 환경 변수와 CA 경로를 넣은 로컬 환경에서 `/api/db-check`를 연다. 성공하면 `now`가 있는 JSON이 나오고, DB를 검증하지 못하면 우선 환경 변수·인증서 경로·서버 접근을 확인한다.
3. **소개 이미지:** 마지막 커밋에서 경로를 `/images/profile.png`로 바꿨지만, 공개 커밋에서 해당 파일은 확인되지 않았다. 배포에서 이미지가 깨지면 `public/images/profile.png`를 포함시키거나, 앞서 커밋한 `mainimage.jpg`로 경로를 맞춘다.

**오늘의 핵심.** 폼의 서버 전송과 DB 접속을 각각 만들었다.<br>두 가지를 따로 검증한 다음, 이후 `createPost`에 DB 저장을 연결해야 실제 글 작성 기능이 된다.

## 03. 검증 및 트러블슈팅

당시 서버 저장은 데이터 INSERT까지 연결되지 않았고 실제 DB 접속은 미검증이다. 환경 변수와 CA 경로, 공개하면 안 되는 설정값을 구분한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 폼 name과 FormData.get() 값의 대응을 확인한다.
- [ ] 서버 검증 결과를 화면에 표시하는 흐름을 따라간다.
- [ ] DB 확인용 API와 실제 게시글 저장 기능의 차이를 설명한다.
