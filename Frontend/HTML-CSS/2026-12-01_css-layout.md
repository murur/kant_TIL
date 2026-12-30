# 2026-12-01 TIL | CSS 선택자·박스 모델·Flex·Grid

## 01. 학습 개요

- **학습일:** 2026-12-01
- **분류:** Frontend/HTML-CSS
- **핵심 키워드:** selector, box model, display, flex, grid, gap
- **한 줄 요약:** CSS 선택자와 박스 모델, Flex·Grid를 활용하여 화면 배치와 반응형 구조를 학습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1. 실습 파일 구성

| 파일 | 학습 내용 |
| --- | --- |
| `style02.html` | HTML 내부에 CSS 작성 |
| `style03.html` | 외부 CSS 파일 연결 |
| `style.css` | 선택자, 버튼, 메뉴, 카드 스타일 |
| `box01.html` | `content-box`와 `border-box` 비교 |
| `flex01.html` | Flex 방향과 정렬 |
| `grid01.html` | Grid 영역으로 페이지 배치 |

### 2. 내부 스타일시트

#### 수업 코드

```txt
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>스타일시트 적용 - 2번째 방식</title>

    <!-- head 안에서 style 설정 -->
    <style>
      /* 태그 선택자를 HTML 태그로 지정 */
      body {
        background-color: bisque;
      }

      /* 클래스는 앞에 .이 붙는다 */
      .btn {
        border: none;
        border-radius: 10px;
        background-color: cadetblue;
        color: aquamarine;
        padding: 10px;
      }
    </style>
  </head>

  <body>
    <p>HTML 스타일시트</p>
    <button type="button" class="btn">구독하기</button>
  </body>
</html>
```

`<style>` 안에 CSS를 작성하면 해당 HTML 문서에 스타일을 적용할 수 있다.

```txt
body {
  background-color: bisque;
}
```

`body`는 **태그 선택자**다. 문서의 배경색을 `bisque`로 지정했다.

```txt
.btn {
  border: none;
  border-radius: 10px;
  background-color: cadetblue;
  color: aquamarine;
  padding: 10px;
}
```

`.btn`은 **클래스 선택자**다. HTML에서는 `class="btn"`으로 지정하고, CSS에서는 앞에 점을 붙여 선택한다.

| 속성 | 의미 |
| --- | --- |
| `border: none` | 테두리 제거 |
| `border-radius: 10px` | 모서리를 둥글게 처리 |
| `background-color` | 배경색 |
| `color` | 글자색 |
| `padding: 10px` | 안쪽 여백을 네 방향 모두 10px로 지정 |

이 버튼에는 클릭 동작을 처리하는 코드가 없어, 현재는 버튼의 모양을 만드는 실습이다.

### 3. 외부 스타일시트 연결

#### 수업 코드

```txt
<!DOCTYPE html>
<html lang="ko>
 <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML 스타일시트 - 외부파일</title>
    <link rel="stylesheet" href="css/style.css">
 </head>
 <body>
    <p>HTML 스타일시트</p>
    <button type="button" class="btn">구독하기</button>
 </body>
</html>
```

외부 CSS는 `<link>`로 연결한다.

```txt
<link rel="stylesheet" href="css/style.css">
```

| 속성 | 의미 |
| --- | --- |
| `rel="stylesheet"` | 연결한 파일이 스타일시트임을 지정 |
| `href="css/style.css"` | CSS 파일의 상대 경로 |

현재 경로는 **HTML 파일이 있는 폴더 아래의** **`css`** **폴더**에서 `style.css`를 찾는다.

| 실제 파일 위치 | 사용할 경로 |
| --- | --- |
| HTML과 같은 폴더 | `style.css` |
| HTML 아래 `css` 폴더 | `css/style.css` |

첨부 파일 이름만으로는 원래 폴더 배치를 확인할 수 없으므로 실제 저장 위치와 비교해야 한다.

#### 닫는 따옴표 수정

원문에는 다음과 같이 닫는 따옴표가 빠져 있다.

```txt
<html lang="ko>
```

다음처럼 고친다.

```txt
<html lang="ko">
```

따옴표가 빠지면 뒤의 마크업까지 속성 값으로 해석될 수 있다. 스타일이 적용되지 않을 때는 CSS 내용뿐 아니라 HTML 문법과 파일 경로도 확인해야 한다.

### 4. 선택자와 공통 스타일

#### 기본 스타일과 버튼

```txt
/* 태그 선택자 */
body {
  background-color: bisque;
  font-family: "Malgun Gothic", "Apple Gothic";
  color: #222;
  line-height: 1.5;
}

/* 클래스 선택자 */
.btn {
  border: none;
  border-radius: 10px;
  background-color: cadetblue;
  color: white;
  padding: 8px 20px;
}
```

`font-family`는 앞에 적힌 글꼴부터 사용 가능한 것을 찾는다. 실제 선택되는 글꼴은 설치 환경에 따라 달라진다.

`line-height: 1.5`는 글자 크기에 대한 줄 높이 배율이다.

`padding`에 값을 두 개 쓰면 **위아래, 좌우** 순서다.

```txt
padding: 8px 20px;
```

위아래에는 8px, 좌우에는 20px의 안 여백을 준다.

#### 내부 CSS와 외부 CSS 비교

| 항목 | `style02.html` | `style.css` |
| --- | --- | --- |
| 버튼 글자색 | `aquamarine` | `white` |
| 안 여백 | 네 방향 10px | 위아래 8px, 좌우 20px |
| 배경색 | `cadetblue` | `cadetblue` |
| 모서리 | 10px | 10px |

두 HTML 파일에 같은 `btn` 클래스가 있어도 **각 문서에서 연결하거나 작성한 CSS**에 따라 결과가 달라진다.

#### 자손 선택자와 자식 선택자

```txt
/* 자손 선택자 */
nav a {
  color: #1d64b0;
  text-decoration: none;
}

/* 자식 선택자 */
nav > ul > li {
  display: inline-block;
  margin-right: 10px;
}

/* 가상 클래스 */
nav a:hover {
  text-decoration: underline;
}
```

| 선택자 | 선택 대상 |
| --- | --- |
| `nav a` | `nav` 안에 있는 모든 자손 링크 |
| `nav > ul > li` | `nav` 바로 아래 `ul`, 그 바로 아래 `li` |
| `nav a:hover` | `nav` 안의 링크에 포인터를 올린 상태 |

공백은 **자손 관계**, `>`는 **바로 아래 자식 관계**를 나타낸다.

`text-decoration: none`으로 기본 밑줄을 없애고, `:hover` 상태에서 다시 밑줄을 표시했다.

#### 프로필 상자

```txt
.profile-body {
  box-sizing: content-box;
  width: min(100%, 300px);
  margin: 10px auto;
  border: 1px solid #1d64b0;
  border-radius: 10px;
  box-shadow: 0px 6px 20px #1d64b0;
  text-align: center;
  background-color: cadetblue;
}
```

| 코드 | 의미 |
| --- | --- |
| `width: min(100%, 300px)` | 부모 기준 100%와 300px 중 작은 폭 사용 |
| `margin: 10px auto` | 위아래 10px, 좌우 자동 여백 |
| `text-align: center` | 내부 텍스트 가운데 정렬 |
| `border-radius` | 모서리 둥글기 |
| `box-shadow` | 상자 그림자 |

그림자 값은 **가로 이동, 세로 이동, 흐림 정도, 색상** 순서다.

```txt
box-shadow: 0px 6px 20px #1d64b0;
```

현재 `content-box`이므로 내용 폭이 300px이면 좌우 테두리가 더해져 테두리까지의 폭은 302px이다.

#### 메뉴를 Flex로 배치

```txt
header {
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}

nav ul {
  display: flex;
  gap: 1.5rem;
  margin: 0;
}
```

`header`와 `nav ul`을 각각 Flex 컨테이너로 만들었다.

`gap`은 항목 사이 간격이다. `rem`은 루트 요소의 글자 크기를 기준으로 한다.

`margin: 0`만으로 `ul`의 기본 `padding`까지 제거되지는 않는다. 또한 앞에서 지정한 `li`의 `margin-right: 10px`도 간격에 영향을 줄 수 있다.

#### 카드 배치

```txt
.card-list {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.work-card {
  flex: 1 1 100px;
  border: 1px solid;
  border-radius: 10px;
  text-align: center;
  background-color: beige;
  color: rgb(234, 57, 57);
}
```

`flex-wrap: wrap`은 공간에 따라 항목이 다음 줄로 넘어갈 수 있게 한다.

```txt
flex: 1 1 100px;
```

| 값 | 속성 | 의미 |
| --- | --- | --- |
| `1` | `flex-grow` | 남는 공간을 나눠 가지며 늘어남 |
| `1` | `flex-shrink` | 공간이 부족하면 줄어들 수 있음 |
| `100px` | `flex-basis` | 주축 방향의 기본 크기 |

실제 배치에는 내용의 최소 크기와 `gap`도 영향을 준다.

#### 제목과 입력창

```txt
h1 {
  font-size: 36px;
  margin: 10px;
}

h2,
h3 {
  margin-top: 10px;
  border-bottom: 1px solid #ccc;
  padding-bottom: 10px;
}

input,
select,
textarea {
  border: 1px solid #ccc;
  border-radius: 5px;
  padding: 8px;
}

.btn:hover {
  background-color: #477d80;
}
```

쉼표로 여러 선택자를 묶으면 같은 규칙을 함께 적용할 수 있다.

`h2`와 `h3`에는 아래 테두리를 넣고, 입력 요소에는 같은 테두리·모서리·안 여백을 적용했다. 버튼은 포인터를 올렸을 때 배경색이 바뀐다.

첨부한 `style03.html`에는 메뉴·카드·입력 요소가 없으므로, 해당 선택자의 효과를 보려면 그 요소들이 있는 HTML에 CSS를 연결해야 한다.

### 5. 박스 모델과 box-sizing

#### 수업 코드

```txt
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Box</title>
    <style>
      .box {
        box-sizing: content-box;
        width: 200px;
        background: #bfdbfe;
        padding: 20px;
        border: 4px solid #1d64b0;
        margin: 30px;
      }

      .fit {
        box-sizing: border-box;
        width: 200px;
        background: #bfdbfe;
        padding: 20px;
        border: 4px solid #1d64b0;
        margin: 30px;
      }
    </style>
  </head>
  <body>
    <div class="box">내용(content)</div>
    <div class="fit">border-box</div>
  </body>
</html>
```

박스는 **내용, 안 여백, 테두리, 바깥 여백**으로 구성된다.

| 영역 | 속성 |
| --- | --- |
| 내용 | `width`, `height` |
| 안 여백 | `padding` |
| 테두리 | `border` |
| 바깥 여백 | `margin` |

`content-box`의 `width`는 내용 폭이고, `border-box`의 `width`는 안 여백과 테두리까지 포함한다. 두 방식 모두 `margin`은 지정 폭에 포함하지 않는다. [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/box-sizing?utm_source=chatgpt.com)

#### 실제 폭 계산

| 구분 | `.box` | `.fit` |
| --- | --- | --- |
| `box-sizing` | `content-box` | `border-box` |
| CSS `width` | 200px | 200px |
| 내용 폭 | 200px | 152px |
| 좌우 안 여백 합 | 40px | 40px |
| 좌우 테두리 합 | 8px | 8px |
| 테두리까지의 폭 | **248px** | **200px** |

```txt
content-box
200 + 20 × 2 + 4 × 2 = 248px

border-box의 내용 폭
200 - 20 × 2 - 4 × 2 = 152px
```

같은 `width: 200px`이라도 실제 상자 폭이 다르다. 두 `div`는 기본적으로 위아래로 배치된다.

### 6. Flex 방향과 정렬

#### 수업 코드

```txt
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Flex 실습 1</title>
    <style>
      .row {
        display: flex;
        gap: 8px;
        justify-content: space-between;
        align-items: center;
        height: 200px;
        background-color: #0000ff;
        flex-direction: column;
      }

      .row div {
        background-color: #bfdbfe;
        padding: 10px;
      }

      .side {
        width: 100px;
      }

      .main {
        flex: 1;
      }
    </style>
  </head>
  <body>
    <div class="row">
      <div class="side">사이드바</div>
      <div class="main">콘텐츠</div>
    </div>
  </body>
</html>
```

클래스 이름은 `row`지만 실제 방향은 `flex-direction: column`이 결정한다. 따라서 현재 파일은 **세로 배치**다.

#### 방향에 따라 달라지는 축

일반적인 가로쓰기 환경에서 축은 다음과 같다. [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts?utm_source=chatgpt.com)

| 방향 | 주축 | 교차축 |
| --- | --- | --- |
| `row` | 가로 | 세로 |
| `column` | 세로 | 가로 |

| 속성 | 역할 |
| --- | --- |
| `justify-content` | 주축 방향의 공간 배분 |
| `align-items` | 교차축 방향의 항목 정렬 |

현재 `column`이므로 `justify-content`는 세로 방향, `align-items`는 가로 방향에 작용한다.

#### 현재 코드에서 확인할 점

```txt
.main {
  flex: 1;
}
```

콘텐츠가 **남는 세로 공간**을 사용한다. 가로 폭을 채우는 설정으로 읽으면 안 된다.

또한 `flex: 1`이 남는 공간을 사용하면 `space-between`이 추가로 나눌 공간이 거의 남지 않을 수 있다.

```txt
.side {
  width: 100px;
}
```

여기에 `.row div`의 좌우 `padding: 10px`이 더해진다. 기본 `content-box` 기준으로 사이드바의 표시 폭은 120px이다.

```txt
내용 100px + 좌우 안 여백 20px = 120px
```

#### 방향 비교용 추가 예시

```txt
.row {
  flex-direction: row;
}
```

기존 방향을 `row`로 바꾸면 주축이 가로가 된다. 수업 원본은 `column`이며, 위 코드는 복습용 변경 예시다.

### 7. Grid 페이지 구성

#### 수업 코드

```txt
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Grid 1</title>
    <style>
      .page {
        display: grid;
        grid-template-columns: 100px 1fr 80px;
        grid-template-rows: auto 1fr auto;
        grid-template-areas:
          "header header header"
          "nav main aside"
          "footer footer footer";
        min-height: 100dvh;
        gap: 10px;
      }

      .p-header {
        grid-area: header;
      }

      .p-nav {
        grid-area: nav;
      }

      .p-main {
        grid-area: main;
      }

      .p-aside {
        grid-area: aside;
      }

      .p-footer {
        grid-area: footer;
      }

      .page > * {
        background-color: #eef2f5;
        padding: 1rem;
        border: 10px;
      }
    </style>
  </head>
  <body>
    <div class="page">
      <header class="p-header">헤더</header>
      <nav class="p-nav">메뉴</nav>
      <main class="p-main">
        콘텐츠
        <p>콘텐츠 예제</p>
      </main>
      <aside class="p-aside">광고</aside>
      <footer class="p-footer">저작권</footer>
    </div>
  </body>
</html>
```

#### 열과 행 만들기

```txt
grid-template-columns: 100px 1fr 80px;
grid-template-rows: auto 1fr auto;
```

| 구분 | 구성 |
| --- | --- |
| 열 | 왼쪽 100px, 중앙 가변 폭, 오른쪽 80px |
| 행 | 위아래는 콘텐츠 등에 맞추고 중앙은 가변 크기 |

`fr`은 Grid에서 사용할 수 있는 공간의 비율 단위다. 고정 열과 간격 등이 공간을 사용한 뒤 중앙 열이 나머지 공간을 활용한다. 콘텐츠 최소 크기에 따라 좁은 화면에서는 넘칠 수도 있다.

#### 영역 이름으로 배치하기

```txt
grid-template-areas:
  "header header header"
  "nav main aside"
  "footer footer footer";
```

| 행 | 1열 | 2열 | 3열 |
| --- | --- | --- | --- |
| 첫째 | header | header | header |
| 둘째 | nav | main | aside |
| 셋째 | footer | footer | footer |

`grid-area`가 이름이 같은 영역에 요소를 배치한다. `header`와 `footer`는 세 열 전체를 차지하도록 구성했다. [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/grid-template-areas?utm_source=chatgpt.com)

#### 동적 뷰포트 높이

```txt
min-height: 100dvh;
```

`dvh`는 브라우저 UI의 펼침·접힘 등에 따라 달라지는 **동적 뷰포트 높이**를 기준으로 한다. 원문 주석의 “주소창의 높이 포함한 화면 크기”보다 이렇게 이해하는 것이 정확하다. [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/length?utm_source=chatgpt.com)

`min-height`는 최소 높이이므로 콘텐츠가 많으면 더 커질 수 있다. `body`의 기본 여백이 남아 있으면 전체 높이가 화면보다 커질 수도 있다.

#### 직접 자식 전체 선택

```txt
.page > * {
  background-color: #eef2f5;
  padding: 1rem;
  border: 10px;
}
```

`>`는 직접 자식, `*`는 모든 요소를 뜻한다. 따라서 `header`, `nav`, `main`, `aside`, `footer`가 선택된다.

`main` 안의 `p`는 `.page`의 직접 자식이 아니므로 이 선택자로 직접 선택되지 않는다.

#### border와 border-radius 구분

```txt
border: 10px;
```

폭만 지정하고 선 스타일을 생략했다. `border-style`의 기본값은 `none`이므로 이 코드만으로는 눈에 보이는 테두리가 생기지 않는다. [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border?utm_source=chatgpt.com)

목적에 따라 다음처럼 보완한다.

```txt
/* 둥근 모서리 */
.page > * {
  border-radius: 10px;
}
```

```txt
/* 눈에 보이는 테두리 */
.page > * {
  border: 1px solid #ccc;
}
```

모서리와 테두리는 서로 다른 속성이며 함께 사용할 수도 있다.

### 8. 오류 확인과 회고

#### 코드에서 확인한 내용

| 확인 항목 | 원인과 보완 방법 |
| --- | --- |
| `style03.html`의 닫는 따옴표 누락 | `<html lang="ko">`로 수정 |
| 외부 CSS가 적용되지 않을 가능성 | `href`와 실제 폴더 배치 확인 |
| `border: 10px`인데 테두리가 보이지 않음 | `solid` 같은 선 스타일 지정 |
| 모서리를 둥글게 만들 목적 | `border-radius` 사용 |
| `.row`가 세로 배치됨 | 실제 선언이 `flex-direction: column` |
| 지정 폭보다 상자가 커짐 | `content-box`에서 추가되는 안 여백·테두리 확인 |
| 메뉴 간격이 예상보다 큼 | `gap`, `margin-right`, 기본 목록 여백을 함께 확인 |
| CSS 규칙이 있는데 변화가 없음 | 선택자에 맞는 HTML 요소가 있는지 확인 |

## 03. 검증 및 트러블슈팅

border는 스타일이 있어야 보이고, content-box에서는 패딩과 테두리가 폭에 추가된다. CSS 연결 경로도 확인한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 같은 width에서 content-box와 border-box의 실제 너비를 비교한다.
- [ ] flex-direction을 바꿔 주축·교차축 정렬 차이를 확인한다.
- [ ] 카드 목록을 Flex와 Grid로 각각 배치하고 화면 폭을 줄여 비교한다.
