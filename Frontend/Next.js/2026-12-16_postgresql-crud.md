# 2026-12-16 TIL | Next.js·PostgreSQL 게시글 CRUD

## 01. 학습 개요

- **학습일:** 2026-12-16
- **분류:** Frontend/Next.js
- **핵심 키워드:** CRUD, pg, parameterized query, Server Action, notFound
- **한 줄 요약:** 샘플 데이터를 PostgreSQL로 옮겨 글 조회·작성·수정·삭제를 서버 액션으로 연결했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

12/15 마지막 커밋 `3713778`을 기준으로 오늘 추가된 두 커밋만 정리했다. 오전 `d3bef77`에서 샘플 배열을 PostgreSQL 조회로 바꿨고, 마지막 `5ea0421`에서 작성·수정·삭제를 DB에 연결했다.

### 상세 학습 순서

1. 샘플 배열을 PostgreSQL 조회로 바꾸기
2. URL의 ID로 게시글 한 건 조회하기
3. 목록과 상세 페이지의 화면 흐름 확인하기
4. 인증서 경로 오류와 다음 확인 사항
5. 새 글을 PostgreSQL에 저장하기
6. 같은 폼으로 기존 글 수정하기
7. 상세 화면에서 글 삭제하기

### STEP 1. 목록: 샘플 배열 대신 DB에 저장된 글 읽기

어제까지는 `lib/posts.ts` 안에 샘플 게시글 두 개를 배열로 적어두었다.<br>`/api/db-check`가 DB에 연결해 시간을 묻는 것과, 글 목록이 DB의 데이터를 읽는 것은 별개였다.<br>오늘은 `getPosts()`가 `public.posts`를 조회하도록 바꿨다.

```ts
export async function getPosts(): Promise<Post[]> {
  await connection();
  const result = await pool.query<Post>(
    "SELECT id, title, content FROM public.posts ORDER BY id DESC",
  );
  return result.rows;
}
```

- `await connection()`: 목록의 DB 조회를 미리 만드는 단계가 아니라 실제 요청을 받은 뒤에 수행하려고 호출한다.
- `SELECT id, title, content`: 화면과 코드가 사용할 컬럼만 가져온다. `public`은 스키마 이름, `posts`는 테이블 이름이다.
- `ORDER BY id DESC`: ID가 큰 글이 위에 온다. 작성 시각을 별도로 정렬하는 코드는 아니다.
- `result.rows`: 쿼리 결과 전체에서 행 배열만 반환한다. 행이 없으면 빈 배열이다.

`Post` 타입은 `lib/types.ts`로 옮겼다. `id: number`, `title: string`, `content: string`으로 조회 결과를 다룬다. `pool.query<Post>()`는 TypeScript에 예상하는 행 모양을 알려주지만, DB에서 데이터가 실제로 있는지 확인하거나 값을 변환하지는 않는다.

### STEP 2. 상세: 주소의 ID로 제목과 본문까지 불러오기

어제 상세 페이지는 주소의 ID를 그대로 보여줬다. 오늘은 `/posts/2`로 들어왔을 때 `await params`로 문자열 `"2"`를 받고, `Number(id)`로 숫자 `2`로 바꾼 뒤 `getPost(2)`를 호출한다.

```ts
export async function getPost(id: number): Promise<Post> {
  const result = await pool.query<Post>(
    "SELECT id, title, content FROM public.posts WHERE id = $1",
    [id],
  );
  return result.rows[0];
}
```

`$1`은 첫 번째 입력값이 들어갈 자리다. `[2]`를 따로 넘기면 PostgreSQL이 조건에 값으로 사용한다. SQL 문장 안에 ID 문자열을 직접 이어 붙이지 않아도 된다. 상세 페이지는 이제 반환된 `post.id`, `post.title`, `post.content`를 렌더링한다. 기존 좋아요 버튼은 그대로 남아 있다.

### STEP 3. 화면에서 무엇이 달라지는가

- **`/posts`**: 기존 목록 화면과 링크는 유지했다. 테스트용 0.5초 지연은 주석 처리해서, 지금은 인위적으로 기다리지 않고 `getPosts()`를 호출한다.
- **`/posts/2`**: DB에 ID 2인 행이 있다면 번호뿐 아니라 그 행의 제목과 본문이 표시되는 구조다.
- **`/posts/999`**: 오전에는 행이 없으면 `rows[0]`이 `undefined`인데도 `post.id`를 바로 읽었다. 마지막 커밋에서 상세·수정 페이지에 `if (!post) notFound()`를 추가해, 조회 결과가 없으면 Not Found 화면으로 보낸다.
- **`/posts/new`**: 오전에는 기존 전송 테스트를 유지했다. 마지막 커밋에서는 `INSERT`로 실제 저장하는 코드를 붙였다. STEP 5에서 이어서 정리한다.

### STEP 4. 인증서 경로 오류 복습과 확인할 점

`lib/db.ts`에서는 사용하지 않는 import 두 줄만 정리했다. `readFileSync(caPATH!, "utf-8")` 방식은 그대로다. 오류 화면에서 경로 인자가 `undefined`였다면, 인증서 파일을 열기도 전에 `process.env.DATABASE_CA_PATH`가 로드되지 않은 상태였다는 뜻이다. `!`는 TypeScript에 값이 있다고 가정하라고 표시할 뿐, 실행 중에 경로를 채워주지 않는다.

목록과 상세 페이지도 이제 `lib/db.ts`를 사용하므로, 같은 설정이 빠져 있으면 두 페이지에서도 SQL 실행 전에 막힐 수 있다. 프로젝트 루트의 `.env.local`에 변수 이름이 정확한지, 가리키는 인증서 파일이 있는지 확인하고 개발 서버를 재시작한다. 경로 오류가 해결된 뒤 `/api/db-check`에서 `now`를 확인하고, 목록과 실제로 있는 글 하나를 확인하면 연결 오류와 조회 오류를 구분하기 쉽다.

소개 페이지의 이미지 참조는 `/images/profile.png`에서 오전에 `/images/mainimage.jpg?`로, 최종에는 `/images/mainimage.jpg`로 수정했다. `.t.mjs`는 Tailwind CSS 컴파일 결과를 보는 점검 스크립트로 추가했다.

**오늘의 복습 포인트:** 목록은 `rows` 전체를, 상세는 조건에 맞는 첫 행 `rows[0]`을 쓴다. 상세는 결과가 없을 수 있으므로 타입 선언만 믿지 말고 화면에서 그 경우를 다뤄야 한다.

### STEP 5. 작성: 서버로 보내던 폼을 DB 저장에 연결하기

오전까지 `createPost()`는 제목과 내용을 받아 로그를 찍고 메시지만 돌려줬다. 마지막 커밋에서는 2초짜리 테스트 지연을 빼고, 받은 제목과 내용을 PostgreSQL에 넣는다.

```ts
await pool.query(
  "INSERT INTO public.posts (title, content) VALUES ($1, $2)",
  [title, content],
);
revalidatePath("/posts");
redirect("/posts");
```

1. 서버에서 제목·내용을 꺼내고 앞뒤 공백을 제거한다. 빈 값이면 안내 문구를 반환한다.
2. `$1`에는 제목, `$2`에는 내용이 들어간다. 쿼리가 실패하면 폼에 “저장 실패”를 표시하고 현재 화면에 남는다.
3. 성공하면 `revalidatePath("/posts")`로 목록을 다시 읽도록 표시하고, `redirect("/posts")`로 목록으로 이동한다. 앞의 함수는 데이터 갱신을, 뒤의 함수는 화면 이동을 맡는다. 둘 다 DB 변경이 성공한 뒤 호출한다.

### STEP 6. 수정: 같은 PostForm에 기존 글을 채워 넣기

상세 화면의 “수정” 링크는 `/posts/2/edit`처럼 해당 글의 수정 페이지로 이동한다. 수정 페이지에서는 `getPost(Number(id))`로 기존 글을 읽고, 결과가 없으면 `notFound()`를 호출한다. 결과가 있으면 `<PostForm action={updatePost} post={post} />`를 렌더링한다.

- **작성 화면:** `post`를 전달하지 않아서 제목과 내용이 비어 있고, 제출할 때는 `createPost`가 실행된다.
- **수정 화면:** `defaultValue`로 기존 제목과 내용을 미리 채우고, 숨은 `name="id"` 입력으로 수정할 글 번호도 보낸다. 제출하면 `updatePost`가 실행된다.

```sql
UPDATE public.posts SET title = $1, content = $2 WHERE id = $3
```

세 번째 값인 ID로 대상을 고르므로 다른 글은 바뀌지 않는다. `rowCount`가 0이면 바뀐 행이 없다는 뜻이라 “수정할 글이 없습니다.”를 반환한다. 성공하면 목록과 해당 상세 주소를 갱신하고, 수정한 글의 상세 화면으로 돌아간다.

### STEP 7. 삭제: 상세 화면에서 글 번호를 보내고 목록으로 돌아가기

`DeletePostForm`은 상세 페이지에서 받은 `id`를 숨은 입력에 넣는다. 폼을 제출하면 `useActionState(deletePost, "")`에 연결된 서버 함수가 실행된다. 처리 중에는 버튼이 비활성화되고 “삭제 중 ...”으로 바뀐다.

```sql
DELETE FROM public.posts WHERE id = $1
```

조건에 맞는 행만 삭제한다. 삭제된 행이 0개면 “삭제할 글이 없습니다.”, 쿼리에 실패하면 “글 삭제에 실패했습니다.”가 폼에 표시되는 구조다. 성공하면 목록과 해당 상세 주소를 갱신한 뒤 목록으로 돌아간다. 상세와 수정 페이지는 조회에 성공했지만 해당 행이 없을 때 `notFound()`로 처리하므로, 삭제한 글 주소를 다시 열면 Not Found 화면으로 이어지는 흐름이다.

### 복습할 때 확인할 순서

1. 테스트 글 작성 → 목록으로 이동하고 새 글이 보이는지 확인.
2. 상세에서 수정 → 제목과 본문이 처음부터 채워지는지, 제출 후 상세에 변경이 반영되는지 확인.
3. 같은 테스트 글 삭제 → 목록에서 사라지고 기존 상세 주소가 Not Found로 이어지는지 확인.

**코드를 보고 보충한 설명:** `required`는 브라우저 입력 확인이다. 수정 함수에는 작성 함수와 같은 서버 공백 검사 로직이 없고, 상세·수정 페이지는 숫자가 아닌 URL ID를 쿼리 전에 걸러내지 않는다. 이 부분은 최종 커밋에서 해결된 것으로 기록하지 않았다. 위 체크는 예상 동작이며, 실제 DB에서 작성·수정·삭제를 실행하지 않았다.

근거: [어제 마지막 3713778](https://github.com/murur/kant-blog/commit/371377863899dab5eca9c62bc0a27b18a31624f8) → [오늘 첫 커밋 d3bef77](https://github.com/murur/kant-blog/commit/d3bef770c3409029028f96ab88ad61b7ece443b0) → [수업 마지막 5ea0421](https://github.com/murur/kant-blog/commit/5ea042194d18c6e00a78b2bd0285e2f07d830279). 코드 비교 기준이며 빌드와 강의 영상은 확인하지 않았다.

## 03. 검증 및 트러블슈팅

인증서 경로 undefined 오류의 원인과 확인 필요 사항이 기록되어 있다. 실제 DB CRUD 실행·빌드는 당시 검증하지 않았다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 환경 변수를 읽고 서버를 다시 시작했는지 확인한다.
- [ ] 테스트 DB에서 작성→조회→수정→삭제 순서로 결과를 확인한다.
- [ ] 잘못된 ID 및 빈 입력의 서버 검증을 별도로 점검한다.
