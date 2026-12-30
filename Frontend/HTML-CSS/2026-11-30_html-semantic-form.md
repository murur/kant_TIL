# 2026-11-30 TIL | HTML 문서 구조·시맨틱 태그·폼

## 01. 학습 개요

- **학습일:** 2026-11-30
- **분류:** Frontend/HTML-CSS
- **핵심 키워드:** HTML, semantic, form, GET/POST, input, label
- **한 줄 요약:** HTML 문서, 이미지·링크·표와 회원가입 폼, 시맨틱 태그로 프로필 화면을 구성했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1 주석과 태그의 기본 형태

```txt
<!-- 주석 comment -->
<!--
태그
    <태그명></태그명>
    <태그명 />
-->
```

주석은 화면에 콘텐츠로 표시되지 않으며 코드 설명이나 임시 비활성화에 사용한다. HTML 요소는 일반적으로 시작 태그와 내용, 종료 태그로 구성된다.

```txt
<p>문단 내용</p>
```

img, input, meta, br, hr처럼 내용을 가질 수 없고 종료 태그를 쓰지 않는 요소도 있다. 이들을 void 요소라고 한다. HTML에서는 `<img>`와 `<img />` 모두 쓸 수 있지만 마지막 /가 요소를 닫는 기능을 추가하는 것은 아니다. div나 p 같은 일반 요소를 `<div />`처럼 쓰는 방식으로 닫을 수는 없다.

### 2 HTML 문서 구조

```txt
<!doctype html>
<html lang="ko">
  <!-- head는 메타 정보와 타이틀 -->
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>나의 블로그</title>
  </head>
  <!-- body는 실제 콘텐츠를 표현하는 영역 -->
  <body>
    <!-- 아래 구간의 콘텐츠가 이 안에 들어간다. -->
  </body>
</html>
```

위 뼈대는 뒤의 수업 콘텐츠가 들어갈 위치를 보여주기 위한 구조 예시다.

| 코드 | 역할 |
| --- | --- |
| `<!doctype html>` | HTML 문서 형식을 선언하고 표준 모드로 해석하도록 한다. |
| html lang="ko" | 문서의 기본 언어를 한국어로 지정한다. |
| head | 인코딩, 문서 제목, 표시 설정 등의 메타 정보를 둔다. |
| meta charset="UTF-8" | 문자 인코딩을 지정한다. |
| meta name="viewport" | 화면 너비에 맞춘 표시와 초기 확대 비율을 지정한다. |
| title | 브라우저 탭 등에 표시할 문서 제목이다. |
| body | 사용자에게 보여줄 실제 콘텐츠를 둔다. |

viewport를 지정하는 것만으로 모든 요소가 반응형이 되는 것은 아니다. 뒤에서 고정 너비로 설정한 동영상 등은 화면 크기에 맞춘 CSS가 별도로 필요할 수 있다.

### 3 제목과 이미지 및 동영상

#### 제목과 이미지

```txt
<h1>나의 블로그 제목</h1>
<p>
  <img src="./images/luna.png" alt="내 사진" width="100" />
</p>
```

h1은 페이지의 주요 제목이다. title은 탭의 제목이고 h1은 본문에 나타나는 제목이다. 제목 단계는 글자 크기만 보고 고르기보다 내용의 구조에 맞춘다.

| 속성 | 이번 코드의 의미 |
| --- | --- |
| src | 현재 HTML 파일을 기준으로 images 폴더의 luna.png를 불러온다. |
| alt | 이미지를 대신 설명하는 텍스트다. |
| width="100" | 이미지 표시 너비를 100 CSS 픽셀로 지정한다. |

이미지 파일이나 경로가 실제로 있어야 표시된다. 파일 존재 여부는 이번 자료만으로 확인하지 않았다.

#### 동영상 예제

```txt
<!--
<p>
  <video
    src="https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/1080/Big_Buck_Bunny_1080_10s_1MB.mp4"
    muted
    width="600"
    autoplay
    loop
  ></video>
</p>
-->
```

수업 원문에서는 동영상 구간 전체가 주석이라 화면에 표시되지 않는다. 주석을 해제하면 아래 속성을 적용한 video 요소가 된다. 외부 영상 URL의 재생 가능 여부는 직접 확인하지 않았다.

| 속성 | 의미 |
| --- | --- |
| muted | 소리를 끈다. |
| width="600" | 표시 너비를 지정한다. |
| autoplay | 자동 재생을 요청한다. |
| loop | 영상이 끝나면 반복한다. |

자동 재생은 브라우저 정책과 사용자 설정에 영향을 받는다. 원문에는 controls가 없어 기본 재생 조작 버튼을 요청하지 않았다. controls를 추가하면 브라우저 기본 조작 UI를 표시할 수 있다.

### 4 목록과 링크

#### 수업 코드

```txt
<p>
  <ol type="i">
    <li>Git & Github</li>
    <li>Docker</li>
    <li>python</li>
  </ol>
  <ul>
    <li>
      <a href="https://ko.wikipedia.org/" target="_blank">Database</a>
    </li>
    <li>ML</li>
  </ul>
</p>
```

ol은 순서가 있는 목록이며 type="i"를 사용해 i, ii, iii 같은 소문자 로마 숫자로 표시한다. ul은 순서가 없는 목록이고 li는 각 항목이다.

a의 href는 이동 주소, 태그 안의 Database는 화면에 표시되는 링크 문구다. target="\_blank"는 새 탐색 컨텍스트를 요청하며 보통 새 탭으로 열린다. 이 링크의 목적지는 위키백과 한국어 첫 화면이다.

#### p 중첩 보완

p는 문단을 나타내며 ol과 ul을 그 안에 넣을 수 없다. 브라우저가 p를 자동으로 닫으면서 소스에서 생각한 구조와 실제 DOM이 달라질 수 있다. 목록을 감싼 p를 제거하면 된다.

```txt
<ol type="i">
  <li>Git & Github</li>
  <li>Docker</li>
  <li>python</li>
</ol>
<ul>
  <li><a href="https://ko.wikipedia.org/" target="_blank">Database</a></li>
  <li>ML</li>
</ul>
```

### 5 회원가입 폼과 GET POST

#### 폼의 시작

```txt
<hr>
<p>
  <h2>회원가입</h2>
  <!--
    GET Method
    user_id = "zack"
    grade = "VIP"
    https://URL/api/login?userName=zack&grade=VIP

    POST Method
    https://URL/api/login
  -->
  <form action="#" method="post">
    <!-- 다음 절의 입력 요소들이 이 안에 들어간다. -->
  </form>
</p>
```

폼의 시작과 끝을 설명하려고 입력 요소를 주석으로 표시했다. 원문의 바깥 p는 h2와 form을 감싸고 있으므로 제거해야 한다. hr은 단락 사이의 주제 전환을 나타내며 기본 스타일에서는 가로선처럼 표시된다.

| 폼 속성 | 의미 |
| --- | --- |
| action | 제출할 대상 URL을 지정한다. |
| method | 제출에 사용할 HTTP 메서드를 지정한다. |

| 메서드 | 일반 HTML 폼의 값 전달 방식 |
| --- | --- |
| GET | URL의 쿼리 문자열로 전달한다. |
| POST | 요청 본문에 전달한다. |

GET 설명 주석의 user\_id와 실제 예시 URL의 userName은 이름이 다르다. 폼에서 제출되는 키는 input의 name이므로 이름을 일치시켜 읽는다. 이번 실제 이름 필드의 name은 userName이다.

현재 action="#"는 현재 문서 URL을 대상으로 하는 예시다. 서버의 회원가입 처리 경로와 저장 로직은 제공되지 않았다. HTML로 입력 화면을 구성한 단계이며 가입 버튼만으로 회원 정보가 DB에 저장되는 상태는 아니다.

#### 구조 보완 예시

```txt
<hr>
<h2>회원가입</h2>
<form action="#" method="post">
  <!-- 입력 요소 -->
</form>
```

### 6 입력 요소와 속성

#### 이름과 비밀번호

```txt
<p>
  <label for="userNameId">이름*</label>
  <input
    type="text"
    id="userNameId"
    name="userName"
    placeholder="이름을 입력하세요(최대 20자리)"
    required
  >
</p>
<p>
  <label for="passwordId">비밀번호*</label>
  <input type="password" id="passwordId" name="pwd" required>
</p>
```

| 속성 또는 요소 | 역할 |
| --- | --- |
| label for | 연결할 입력 요소의 id를 가리킨다. |
| id | 문서 안에서 요소를 식별한다. 같은 문서에서 중복되지 않게 지정한다. |
| name | 폼 제출 시 값과 함께 전달할 키다. |
| type="text" | 한 줄 텍스트를 입력한다. |
| type="password" | 입력 문자를 가려 표시한다. |
| placeholder | 입력값이 없을 때 안내 문구를 표시한다. |
| required | 기본 브라우저 검증에서 필수 입력으로 처리한다. |

label의 for="userNameId"와 input의 id="userNameId"가 연결돼 있다. 이름에 김동현을 입력하면 제출 키는 userName이다. 라벨의 \*는 화면상의 표시이며 실제 필수 입력 동작은 required가 만든다.

placeholder에 최대 20자리라고 써도 길이가 제한되지는 않는다. 제한을 적용하려면 maxlength를 추가한다. 아래는 보완 예시다.

```txt
<input
  type="text"
  id="userNameId"
  name="userName"
  placeholder="이름을 입력하세요(최대 20자리)"
  maxlength="20"
  required
>
```

#### 라디오 버튼

```txt
<p>
  <label for="male">남성</label>
  <input type="radio" id="male" name="gender" value="M">
  <label for="female">여성</label>
  <input type="radio" id="female" name="gender" value="F">
</p>
```

같은 name="gender"를 사용해 같은 그룹으로 묶었다. 이 그룹에서 하나를 선택하면 다른 선택은 해제된다. 남성을 선택하면 gender=M, 여성을 선택하면 gender=F가 제출된다. 원문에는 required가 없어 선택하지 않을 수도 있고, 선택하지 않으면 해당 라디오 그룹 값이 제출되지 않는다.

#### 체크박스

```txt
<p>
  <span>관심 기술 스택(중복가능)</span>
  <br>
  <label for="tech1">Database</label>
  <input type="checkbox" id="tech1" name="techStack" value="database">
  <label for="tech2">python</label>
  <input type="checkbox" id="tech2" name="techStack" value="python">
  <label for="tech3">Next.js</label>
  <input type="checkbox" id="tech3" name="techStack" value="Next.js">
</p>
```

체크박스는 여러 항목을 함께 선택할 수 있다. 같은 name이어도 라디오 버튼처럼 하나로 제한되지 않는다. Database와 python을 선택하면 techStack 키에 database와 python이라는 값이 각각 전달된다. 체크하지 않은 항목은 제출되지 않으며 서버에서 같은 키의 여러 값을 읽을 수 있게 처리해야 한다.

span은 문장 일부를 묶을 때 쓰고 br은 줄바꿈을 만든다. 라디오·체크박스 그룹을 더 명확하게 표현하는 fieldset과 legend는 추가 학습할 수 있는 요소다.

#### select와 option

```txt
<p>
  <label for="emailDomain">이메일 선택:</label>
  <select id="emailDomain" name="emailDomain">
    <option value="naver.com">naver.com</option>
    <option value="gmail.com" selected>gmail.com</option>
  </select>
</p>
```

select는 선택 목록, option은 각 선택 항목이다. selected 때문에 초기에는 gmail.com이 선택된다. 선택값은 emailDomain 키로 제출된다. 뒤의 email 입력칸과는 별개의 필드로, 두 값을 자동으로 합치는 코드는 없다.

#### 여러 줄 자기소개

```txt
<p>
  <label for="intro">자기소개</label>
  <textarea
    id="intro"
    name="intro"
    rows="5"
    cols="30"
    placeholder="자기소개 입력해주세요."
  ></textarea>
</p>
```

textarea는 여러 줄 입력에 사용한다. rows와 cols는 기본 표시 크기에 영향을 주며 입력할 수 있는 최대 줄 수나 글자 수를 제한하는 속성은 아니다. 기본 내용을 넣으려면 시작 태그와 종료 태그 사이에 작성한다.

#### 이메일 숫자 날짜

```txt
<p>
  <input type="email" id="email" name="email">
  <input type="number" id="age" name="age">
</p>
<p>
  <input type="date" name="joinDate">
</p>
```

| type | 입력 의미 | 이번 코드에서 확인할 점 |
| --- | --- | --- |
| email | 이메일 형식의 입력 | required가 없어서 빈칸도 가능하다. |
| number | 숫자 입력 | age라는 이름만으로 나이 범위가 제한되지 않는다. |
| date | 날짜 입력 | 표시 UI는 브라우저에 따라 다르며 제출 값은 보통 YYYY-MM-DD 형식이다. |

이 세 입력에는 label 연결이 없어 사용자가 무엇을 입력하는지 명확하게 표시하도록 보완할 수 있다.

```txt
<!-- label을 보완한 예시 -->
<label for="email">이메일</label>
<input type="email" id="email" name="email">

<label for="age">나이</label>
<input type="number" id="age" name="age">

<label for="joinDate">가입일</label>
<input type="date" id="joinDate" name="joinDate">
```

#### 제출 버튼

```txt
<p>
  <button type="submit">가입</button>
</p>
```

submit은 폼 제출 버튼이다. 기본 검증에서 required 항목이 비어 있으면 브라우저가 제출을 막는다. 서버에서의 가입 처리 성공은 별도 응답으로 확인해야 한다.

#### 선택한 값이 전달되는 형태

아래는 동작을 이해하기 위한 가상의 입력 예시다. 실제 제출 결과를 캡처한 내용은 아니다.

| name | 예시 값 |
| --- | --- |
| userName | 김동현 |
| pwd | 사용자가 입력한 비밀번호 |
| gender | M |
| techStack | database |
| techStack | python |
| emailDomain | gmail.com |
| intro | 백엔드 개발을 공부하고 있습니다. |
| email | [example@example.com](mailto:example@example.com) |
| age | 30 |
| joinDate | 2026-11-30 |

입력 요소의 id가 아니라 name이 키로 전달된다는 점을 확인한다.

### 7 표 만들기

```txt
<table border="2">
  <!-- 제목 셀 -->
  <tr>
    <th>이름</th>
    <th>점수</th>
  </tr>
  <!-- 데이터 행 -->
  <tr>
    <td>홍길동</td>
    <td>70</td>
  </tr>
  <tr>
    <td>이몽 룡</td>
    <td>90</td>
  </tr>
</table>
```

tr은 표의 행, th는 제목 셀, td는 데이터 셀이다. 원문 주석의 열은 tr의 의미에 맞춰 데이터 행으로 정리했다. 이름의 이몽 룡 표기는 수업 자료 그대로 유지했다.

| 이름 | 점수 |
| --- | --- |
| 홍길동 | 70 |
| 이몽 룡 | 90 |

위 표는 코드에 담긴 데이터의 표시 예시다. border="2"는 오래된 표현 속성이며 현재 표 테두리 스타일은 CSS로 지정한다. 아래는 대체 방법을 보여주는 추가 학습 예시다.

```txt
<style>
  table { border-collapse: collapse; }
  th, td { border: 2px solid black; }
</style>
```

CSS는 문서의 head 등에 두고 table의 border 속성을 제거해 적용할 수 있다. th에 scope="col"을 지정하면 열 제목이라는 관계를 더 명확하게 할 수 있다.

### 8 시맨틱 태그로 프로필 구성

시맨틱 태그는 콘텐츠의 역할을 표현한다. 올바른 문서 구조는 보조 기술의 탐색과 코드 이해를 돕고, 검색엔진이 내용을 이해하는 데도 활용될 수 있다. 태그를 쓰는 것만으로 검색 순위가 보장되지는 않는다.

#### 수업 코드

아래는 전송용 표기를 정리한 원문이다. lang, p 중첩, 본문 철자는 뒤의 수정 예시에서 설명한다. 프로젝트 제목은 수업 예제의 텍스트이며 실제 완성한 포트폴리오 프로젝트로 검증한 내용은 아니다.

```txt
<!-- 시맨틱 태그
 - 검색엔진에 최적화
 - 웹 접근성
 - 소스코드의 가독성
-->
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>김동현 | 프로필</title>
  </head>
  <body>
    <!-- 페이지의 머리말 -->
    <header>
      <!-- 메뉴 링크 -->
      <nav>
        <p><h2>김동현 KimDongHyun</h2></p>
        <ul>
          <li><a href="#about">소개</a></li>
          <li><a href="#works">작업물</a></li>
          <li><a href="#contact">연락처</a></li>
        </ul>
      </nav>
    </header>

    <!-- 실제 콘텐츠 -->
    <main>
      <section id="about">
        <h2>안녕하세요. 김동현입니다.</h2>
        <p>백앤드 개발 지망생입니다.</p>
      </section>
      <section id="works">
        <h2>참여 프로젝트</h2>
        <article>
          <p>공연장 관리시스템</p>
          <p>선물옵션 모니터링</p>
          <p>물류관리 시스템</p>
        </article>
      </section>
      <section id="contact">
        <h2>연락처</h2>
        <address>
          <a href="mailto:learner@example.com">learner@example.com</a>
        </address>
      </section>
    </main>

    <footer>
      <p><small>Copywrite 2026 KimDongHyun</small></p>
    </footer>
  </body>
</html>
```

#### 태그별 역할

| 태그 | 이번 페이지에서의 역할 |
| --- | --- |
| header | 페이지의 소개와 탐색 요소를 포함하는 머리말 |
| nav | 소개·작업물·연락처로 이동하는 주요 메뉴 |
| main | 페이지의 중심 콘텐츠 |
| section | 소개, 작업물, 연락처처럼 주제로 나눈 영역 |
| article | 독립적으로 이해하거나 재사용할 수 있는 콘텐츠 단위 |
| address | 문서 또는 관련 article의 작성자 연락 정보 |
| footer | 저작권 등의 바닥글 정보 |
| small | 저작권 문구 같은 부가 정보 |

section은 보통 제목과 함께 주제를 묶고, article은 하나의 글이나 프로젝트 소개처럼 독립적인 단위를 표현한다. 프로젝트 이름만 나열하려는 목적이면 목록도 적합하다. 각 프로젝트를 제목과 설명이 있는 독립 소개로 확장한다면 article로 하나씩 묶을 수 있다.

#### 페이지 안에서 이동하기

```txt
<a href="#about">소개</a>
<section id="about">
  <h2>안녕하세요. 김동현입니다.</h2>
</section>
```

#about은 현재 문서에서 id="about"인 위치를 가리킨다. #works와 #contact도 같은 방식이다. 메뉴 링크와 이동 대상의 id가 정확히 일치해야 한다.

#### 이메일 링크

```txt
<address>
  <a href="mailto:learner@example.com">learner@example.com</a>
</address>
```

mailto는 설정된 메일 처리 앱이나 서비스로 이메일 작성을 요청하는 링크다. 클릭만으로 메일을 자동 발송하는 코드는 아니다.

### 9 코드에서 수정할 부분

| 수업 코드 | 확인한 내용 | 보완 방법 |
| --- | --- | --- |
| p 안의 ol·ul | 문단 안에 목록을 넣은 구조 | 바깥 p 제거 |
| p 안의 h2·form | 문단 안에 제목과 폼을 넣은 구조 | 제목과 form을 독립 배치 |
| p 안의 h2 이름 | 제목을 문단으로 감싼 구조 | p 제거, 대표 이름은 h1 사용 고려 |
| lang="en" | 본문 대부분이 한국어 | lang="ko"로 수정 |
| 최대 20자리 placeholder | 안내 문구만 존재 | maxlength="20" 추가 |
| label 없는 입력 3개 | 입력 목적 연결 부족 | id와 for가 일치하는 label 추가 |
| table border | 오래된 표현 속성 | CSS border로 지정 |
| 백앤드 | 본문 철자 | 백엔드 |
| Copywrite | 저작권 문구 의도와 맞지 않는 철자 | Copyright 또는 © |
| action="#" | 현재 페이지로 제출하는 예시 | 서버 연결 단계에서 처리 URL 지정 |

이 항목들은 코드 검토로 확인한 내용이다. 실제 콘솔 오류나 수정 후 브라우저 화면을 확인한 경험으로 꾸며 적지 않았다.

#### 프로필 머리말 보완 예시

```txt
<html lang="ko">
  <!-- head와 나머지 콘텐츠는 수업 코드 참고 -->
  <body>
    <header>
      <h1>김동현 KimDongHyun</h1>
      <nav>
        <ul>
          <li><a href="#about">소개</a></li>
          <li><a href="#works">작업물</a></li>
          <li><a href="#contact">연락처</a></li>
        </ul>
      </nav>
    </header>
  </body>
</html>
```

이름을 대표 제목으로 두고 탐색 메뉴와 구분한 구조 예시다. 전체 프로필 본문을 대체하는 완성 파일은 아니므로 기존 main과 footer를 함께 사용한다. 본문의 소개 문구는 백엔드로, footer는 다음처럼 다듬을 수 있다.

```txt
<p>백엔드 개발 지망생입니다.</p>
<footer>
  <p><small>© 2026 KimDongHyun</small></p>
</footer>
```

## 03. 검증 및 트러블슈팅

form의 name/value, 속성 및 태그 중첩을 점검한다. 개선 예제는 원본 수업 코드와 구분한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] header/nav/main/footer의 역할과 h1 사용 위치를 설명한다.
- [ ] label과 input을 연결한 폼에서 이름·선택값이 전달되는 모양을 확인한다.
- [ ] GET과 POST의 차이를 예제로 비교하고 비밀번호를 URL에 노출하지 않는다.
