# 2026-12-30 TIL | FastAPI 백엔드 기초와 API 라우팅

## 01. 학습 개요

- **학습일:** 2026-12-30 (Asia/Seoul)
- **학습 분야:** Backend/FastAPI
- **기록 상태:** 수업 중 3차 누적 기록
- **핵심 키워드:** FastAPI, Pydantic, Enum, Field, None, 딕셔너리 컴프리헨션, 상품 조회, HTTPException, 404·422, 쿼리 매개변수
- **한 줄 요약:** FastAPI API와 쿼리 계산에 이어 Enum·Field로 상품 모델을 확장하고, ID 기준 메모리 딕셔너리 조회와 없는 상품의 404 처리를 구현했다.

### 기록 기준과 학습 목표

현재 기록은 10:47의 1차 `5c06516`, 11:50의 2차 `b07bba7`, 13:50의 3차 `ddeecb9` 커밋까지 누적 반영했다.

STEP 1\~8은 1차, STEP 9\~14는 2차, STEP 15\~19는 3차의 학습 기록이다.

단계별 코드와 검증은 당시 상태로 보존한다.

최신 상품 데이터·조회·오류 응답은 STEP 15\~19와 3-7의 3차 검증을 기준으로 확인한다.

1차 작성 당시 로컬에서만 확인했던 `tags=["상품"]`은 이제 2차 커밋에도 포함되어 있다.

강의 영상·음성은 이번 업데이트에서 확인하지 않았다.

전날인 12/29 TIL은 OPICK의 관리자 화면 정리와 최종 시연에 관한 기록이다.  
오늘은 Python 백엔드 수업으로 넘어갔다.  
수업 저장소에는 오늘 과거 저장소를 합친 병합 커밋이 함께 들어 있어 날짜만으로 모든 변경을 오늘의 학습으로 판단하지 않았다.  
실제 수업 변경은 직전 커밋 `94eb6b4`와 수업 커밋 `5c06516`을 비교해 확인했다.

- FastAPI 객체와 경로 데코레이터가 요청을 Python 함수에 연결하는 과정을 설명한다.
- GET 요청의 경로와 함수가 반환하는 JSON 응답을 연결한다.
- 경로 매개변수의 문자열이 int로 변환되고 검증되는 과정을 이해한다.
- 상품 기능을 APIRouter로 분리하고 main 앱에 등록한다.
- prefix와 개별 경로를 합쳐 최종 URL을 계산한다.
- 실제 테스트 결과, 수정 제안, 아직 검증하지 않은 내용을 구분한다.

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> 이 문서는 당일 커밋별 누적 학습 기록이다.  
1차·2차의 이전 코드도 남겨 변화 과정을 비교하며, 최신 상품 조회 동작은 STEP 15\~19에 이어서 정리한다.

### STEP 1. 백엔드 프로젝트와 실행 환경 확인

오늘 커밋에서는 `05_backend/fastapi-project`에 다음 7개 파일이 새로 추가됐다.

| 파일 | 역할 |
| --- | --- |
| `.python-version` | 프로젝트에서 사용할 Python 계열을 3.15로 지정 |
| `pyproject.toml` | 프로젝트 이름, Python 요구 버전, 의존성 정의 |
| `uv.lock` | 의존성 해결 결과를 기록해 환경 재현에 사용 |
| `main.py` | FastAPI 앱 생성, 기본 경로 정의, 상품 라우터 등록 |
| `routers/__init__.py` | routers 폴더를 패키지로 구성하는 파일이며 현재는 비어 있음 |
| `routers/items.py` | 상품 관련 라우터와 경로 매개변수 처리 |
| `README.md` | 프로젝트 설명용 파일이며 현재는 비어 있음 |

`pyproject.toml`에서 확인한 설정:

```toml
[project]
name = "fastapi-project"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.15"
dependencies = [
    "fastapi[standard]>=0.170.4",
]
```

프로젝트 이름과 버전은 이 프로젝트 자체의 정보다.  
`requires-python`은 실행에 필요한 Python 버전 조건이고, dependencies는 설치할 패키지 조건이다.  
FastAPI 뒤의 `[standard]`는 표준 실행 도구 등을 포함하는 선택 의존성 묶음을 지정한다.  
이번 검증에 사용한 프로젝트 환경의 실제 버전은 Python 3.15.2와 FastAPI 0.170.4였다.

**복습용 재현 순서 — 실제 터미널 입력 원문은 미확인:**

```bash
# 새 실습 프로젝트를 만들 때만 실행
mkdir fastapi-project
cd fastapi-project
uv init --no-package
uv add "fastapi[standard]"

# main.py와 routers 파일을 작성한 뒤 개발 서버 실행
uv run fastapi dev main.py
```

| 명령 | 실행하는 이유 |
| --- | --- |
| `mkdir fastapi-project` | 새 실습 파일을 담을 폴더 생성 |
| `cd fastapi-project` | 프로젝트 폴더 안에서 이후 명령 실행 |
| `uv init --no-package` | 배포용 Python 패키지 구조 없이 프로젝트 설정 생성 |
| `uv add "fastapi[standard]"` | FastAPI와 실행에 사용할 의존성을 추가 |
| `uv run fastapi dev main.py` | 프로젝트 환경에서 `main.py`의 앱을 개발 모드로 실행 |

이미 저장소에 있는 프로젝트를 이어서 열 때는 새 폴더나 프로젝트를 다시 만들지 않는다.  
해당 프로젝트 폴더로 이동해 필요하면 `uv sync`로 잠금 파일 기준 환경을 맞춘 뒤 실행한다.  
위 명령은 현재 파일 구조를 재현하기 위한 설명이며 수업 시간에 정확히 이 명령을 입력했다는 증거로 작성한 것은 아니다.  
개발 서버 실행 명령은 [FastAPI 공식 문서](https://fastapi.tiangolo.com/tutorial/first-steps/)도 참고했다.

### STEP 2. FastAPI 앱 만들기

파일: `main.py`

```py
from fastapi import FastAPI

app = FastAPI(title="상품")
```

`from fastapi import FastAPI`는 설치된 fastapi 패키지에서 앱을 만들 클래스를 가져온다.  
`FastAPI(...)`를 호출해 실제 앱 객체를 만들고 app이라는 변수에 담는다.  
이 app에 요청 경로를 등록하고, 실행 도구가 이 객체를 찾아 요청을 전달한다.  
`title="상품"`은 API 문서에 사용할 제목이며 `/상품`이라는 URL을 만드는 설정은 아니다.

이전 Python 수업에서 클래스를 호출해 객체를 만들었던 흐름과 연결된다.  
React에서 화면을 구성하는 컴포넌트를 만들었다면, 여기서는 요청을 받아 응답하는 서버 앱을 구성한다.

### STEP 3. 루트 GET API와 JSON 응답

파일: `main.py`

```py
@app.get("/")
def root():
    return {"message": "Hello World"}
```

`@app.get("/")`는 루트 경로 `/`에 들어온 GET 요청을 바로 아래의 root 함수와 연결한다.  
이것이 오늘 코드에서 사용한 경로 데코레이터다.  
브라우저 주소창에서 루트 URL을 요청하거나 HTTP 클라이언트가 GET 요청을 보내면 FastAPI가 함수를 실행한다.

실행 흐름:

1. 클라이언트가 `GET /` 요청을 보낸다.
2. FastAPI가 GET과 `/`에 맞는 경로를 찾는다.
3. root 함수가 실행되어 Python 딕셔너리를 반환한다.
4. FastAPI가 이를 JSON 응답으로 직렬화해 전달한다.

```json
{"message": "Hello World"}
```

반환한 값은 함수 안에서는 Python 딕셔너리이고, 클라이언트가 받는 응답 본문은 JSON이다.  
서버가 기본 포트 8000에서 실행 중이라면 브라우저에서 확인할 주소는 `http://127.0.0.1:8000/`이다.  
이번 정리에서는 실제 포트를 열어 브라우저를 조작하는 대신 TestClient로 같은 앱의 응답을 확인했다.

### STEP 4. HTTP 메서드와 /ping 경로

`main.py`에는 `GET, POST, PUT, PATCH, DELETE`가 주석으로 정리되어 있다.  
이번 커밋에서 실제로 등록한 메서드는 GET이다.

| 메서드 | 코드 보고 보충한 일반적 용도 | 이번 커밋 |
| --- | --- | --- |
| GET | 리소스를 조회 | 구현 |
| POST | 데이터를 제출해 생성 등의 처리를 요청 | 이름만 주석에 등장 |
| PUT | 리소스의 전체 표현을 교체 | 이름만 주석에 등장 |
| PATCH | 리소스의 일부 변경 | 이름만 주석에 등장 |
| DELETE | 리소스 삭제 | 이름만 주석에 등장 |

메서드와 경로를 함께 봐야 어떤 API인지 결정할 수 있다.  
위 표의 일반적 역할은 용어 이해를 위한 보충 설명이며 오늘 CRUD 전체를 구현했다는 뜻이 아니다.

파일: `main.py`

```py
@app.get("/ping")
def check_server():
    return {"status": "pong"}
```

서버가 요청을 처리하는지 간단히 살펴볼 수 있는 별도 경로를 만들었다.  
루트 API와 같은 방식으로 `GET /ping`을 check\_server 함수에 연결하고 status가 pong인 JSON을 반환한다.

```json
{"status": "pong"}
```

소스의 주석은 `http://127.0.0.1/ping`이지만 기본 개발 포트 8000으로 실행했다면 접속 주소에도 `:8000`을 넣어야 한다.  
포트가 다르면 같은 컴퓨터여도 다른 서버로 요청할 수 있으므로 실제 실행 주소를 확인한다.

### STEP 5. 상품 API를 APIRouter로 분리

기본 경로와 상품 경로를 한 파일에 계속 추가하는 대신 상품 기능을 `routers/items.py`로 분리했다.  
이 파일에서 상품 라우터를 만들고 `main.py`에서 앱에 연결한다.

파일: `routers/items.py` — 커밋에 저장된 코드

```py
from fastapi import APIRouter

router = APIRouter(prefix="/items")

@router.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id}
```

APIRouter는 여러 경로를 묶어 관리하는 객체다.  
`prefix="/items"`는 이 라우터에 들어 있는 개별 경로 앞에 공통으로 붙일 문자열이다.  
라우터를 만들기만 해서는 main 앱에 연결되지 않으므로 등록 과정도 필요하다.

파일: `main.py` — 라우터를 가져와 등록

```py
from routers.items import router as items_router

# app 생성과 기본 경로 정의 뒤
app.include_router(items_router)
```

| 핵심 줄 | 역할 |
| --- | --- |
| `from routers.items import router` | 상품 파일에서 만든 router 객체를 가져옴 |
| `as items_router` | 가져온 객체를 `main.py`에서는 더 구체적인 이름으로 사용 |
| `app.include_router(items_router)` | 상품 라우터의 경로들을 앱에 등록 |

`as`는 가져온 이름에 별칭을 붙이는 문법이다.  
객체를 복제하거나 별도의 서버를 만드는 문법이 아니다.  
라우터 분리와 prefix·tags의 역할은 [FastAPI 공식 문서](https://fastapi.tiangolo.com/tutorial/bigger-applications/)도 참고했다.

### STEP 6. prefix와 개별 경로를 합쳐 최종 URL 계산하기

1차 커밋에서는 공통 접두어와 개별 경로 모두에 `/items`가 들어 있다.

| 구분 | 값 |
| --- | --- |
| 라우터 prefix | `/items` |
| 개별 경로 | `/items/{item_id}` |
| 최종 등록 경로 | `/items/items/{item_id}` |
| item\_id가 123일 때 실제 요청 경로 | `/items/items/123` |

코드의 주석에는 `/items/123`을 예로 적었지만 현재 등록 결과는 다르다.  
TestClient와 OpenAPI 스키마에서 중복 경로를 실제로 확인했다.  
이 부분의 수정 방향과 수정 예제 검증 결과는 아래 트러블슈팅에 기록한다.

### STEP 7. 경로 매개변수와 int 타입 검증

파일: `routers/items.py`

```py
def read_item(item_id: int):
    return {"item_id": item_id}
```

경로의 `{item_id}`는 URL에서 값을 받아 넣을 자리다.  
함수의 매개변수 이름도 item\_id로 맞춰 해당 값을 받는다.  
실제 요청 주소에는 중괄호 문자열 대신 123처럼 구체적인 값을 넣는다.

FastAPI는 요청 경로에서 얻은 값을 `int` 조건에 맞게 변환·검증한다.  
문자열 형태의 `"123"`이 전달되면 함수에서는 정수 123으로 받으므로 응답도 숫자로 나간다.  
정수로 변환할 수 없는 abc를 넣으면 함수의 정상 응답 대신 검증 오류를 돌려준다.

| 입력 | 1차 커밋 기준 경로 | 결과 |
| --- | --- | --- |
| 123 | `/items/items/123` | 200, `{"item_id": 123}` |
| abc | `/items/items/abc` | 422, item\_id 정수 변환 오류 |
| 올바른 숫자지만 등록되지 않은 URL | `/items/123` | 404, 경로를 찾지 못함 |

422는 등록된 경로의 입력값 검증에 실패한 경우이고, 404는 요청한 경로 자체를 찾지 못한 경우다.  
단순히 오류가 난다고만 보기보다 요청한 경로와 입력값을 나누어 확인한다.  
타입에 따른 변환·검증은 [경로 매개변수 공식 문서](https://fastapi.tiangolo.com/tutorial/path-params/)를 참고했다.

이전 Next.js의 `[id]` 폴더와 마찬가지로 URL 안의 변하는 값을 다룬다는 점이 연결된다.  
이번 FastAPI 코드는 파일 이름 대신 데코레이터의 `{item_id}`로 경로를 선언한다.  
현재 함수는 받은 번호를 그대로 반환하며 실제 상품 DB를 조회하지는 않는다.

### STEP 8. 1차 푸시 후 로컬에서 추가했던 문서 태그와 API 문서

커밋 뒤 로컬의 `routers/items.py`에는 다음 변경이 추가되어 있다.

```py
router = APIRouter(prefix="/items", tags=["상품"])
```

`tags=["상품"]`은 API 문서에서 관련 경로를 상품이라는 그룹으로 묶는 설정이다.  
URL 경로를 바꾸거나 상품 데이터를 생성하는 기능은 아니다.  
현재 로컬 OpenAPI 결과에서 상품 경로의 tags가 `["상품"]`으로 들어간 것을 확인했다.

브라우저에서 복습할 때 확인할 위치:

| 경로 | 확인할 내용 | 이번 작성에서 확인한 범위 |
| --- | --- | --- |
| `/docs` | 요청을 직접 실행할 수 있는 API 문서 | 브라우저 화면 미확인 |
| `/redoc` | 다른 형식의 API 문서 | 브라우저 화면 미확인 |
| `/openapi.json` | API 제목, 경로, 타입, 태그가 들어 있는 스키마 | TestClient로 실제 확인 |

이 경로들은 별도 서버가 아니라 같은 FastAPI 앱에서 제공하는 문서와 스키마다.  
문서 화면에 표시된 경로가 예상과 다르면 스키마의 실제 경로와 데코레이터·prefix 설정을 함께 살펴본다.

### 2차 업데이트 개요 — b07bba7

11:50에 커밋한 「백앤드 수업 API 2차」는 1차 커밋 `5c06516` 바로 다음 변경이다.

아래 STEP 9부터는 1차에 이어 새로 추가한 내용이다.

상품 조회의 `/items` 중복은 아직 남아 있고, 이번에 추가한 합계 경로는 `/items/order/{item_id}`로 정상 등록된다.

| 변경 | 1차 | 2차 |
| --- | --- | --- |
| 상품 데이터 형태 | item\_id를 딕셔너리로 반환 | Item 모델의 id·name 반환 |
| 상품 모델 파일 | 없음 | models/[item.py](http://item.py), models/**init**.py 추가 |
| 조회 함수 반환 타입 | 별도 지정 없음 | `-> Item` 지정 |
| 상품 문서 그룹 | 로컬에서만 tags 확인 | tags 설정이 이번 커밋에 포함 |
| 계산 API | 없음 | GET /items/order/\{item\_id\} 추가 |
| 쿼리 매개변수 | 설명 없음 | price·qty의 int 타입과 기본값 사용 |

### STEP 9. Pydantic으로 상품 데이터 구조 정의

파일: `models/item.py`

```py
from pydantic import BaseModel

class Item(BaseModel):
    id: int
    name: str
```

`BaseModel`은 데이터 구조와 타입 검증 기능을 제공하는 Pydantic의 기본 클래스다.

`class Item(BaseModel)`은 이를 상속해 상품 데이터의 형태를 정의한다.

오늘 정의한 상품은 정수 id와 문자열 name을 가진다.

| 코드 | 역할 |
| --- | --- |
| `from pydantic import BaseModel` | 검증 기능을 제공하는 기본 클래스 가져오기 |
| `class Item(BaseModel)` | 상품 데이터용 모델 정의 |
| `id: int` | 상품 id 필드의 타입 지정 |
| `name: str` | 상품 이름 필드의 타입 지정 |

두 필드에는 기본값이 없으므로 필수 데이터다.

일반 Python 클래스 수업에서 배운 상속 문법을 활용하지만, BaseModel이 제공하는 데이터 검증과 변환 기능이 추가된다.

이번 코드에는 별도의 `__init__()`을 직접 작성하지 않아도 `Item(id=..., name=...)`으로 모델 객체를 만들 수 있다.

모델은 DB 테이블을 만들거나 SQL을 실행하는 기능이 아니다.

참고: [Pydantic Models](https://docs.pydantic.dev/latest/concepts/models/)

### STEP 10. Item 객체를 반환하고 응답 타입 연결

파일: `routers/items.py`

```py
from fastapi import APIRouter
from models.item import Item

router = APIRouter(prefix="/items", tags=["상품"])

@router.get("/items/{item_id}")
def read_item(item_id: int) -> Item:
    return Item(id=item_id, name="기계식 키보드")
```

`from models.item import Item`은 별도 파일에서 정의한 상품 모델을 가져온다.

`item_id: int`는 요청에서 받는 값의 타입이고, `-> Item`은 이 함수가 반환할 데이터의 타입이다.

입력 타입과 반환 타입은 서로 다른 위치와 역할을 가진다.

실행 흐름:

1. 실제 등록된 경로 `/items/items/123`으로 GET 요청을 보낸다.
2. FastAPI가 item\_id를 정수 123으로 변환·검증한다.
3. `Item(id=123, name="기계식 키보드")` 객체를 만든다.
4. FastAPI가 Item 반환 타입에 맞는 응답을 처리하고 JSON으로 전달한다.

```json
{"id": 123, "name": "기계식 키보드"}
```

1차의 응답 키는 item\_id였지만, 2차에는 모델 필드 이름인 id와 name으로 바뀌었다.

FastAPI는 이 반환 타입을 API 문서의 응답 스키마에도 반영한다.

일반 Python의 타입 표기만으로 모든 런타임 검증이 자동 수행된다고 생각하지 않고, 여기서는 FastAPI와 Pydantic이 타입 정보를 사용한다는 점을 구분한다.

원문 주석은 DB에서 상품명을 조회하는 흐름을 언급하지만 실제 함수에는 DB 쿼리가 없다.

현재 이름은 항상 `기계식 키보드`로 고정되고 id만 요청값에 따라 바뀐다.

DB 연동을 완료한 기능으로 기록하지 않는다.

참고: [FastAPI Response Model](https://fastapi.tiangolo.com/tutorial/response-model/)

### STEP 11. 경로 매개변수와 쿼리 매개변수 구분

수업 코드의 주석에 다음 URL 형태가 추가됐다.

```txt
http://127.0.0.1:8000/items/123?q=abc
```

| URL 조각 | 의미 |
| --- | --- |
| `/items/123` | 리소스를 가리키는 경로 |
| `123` | 경로 안에 들어간 item\_id 값 |
| `?` | 쿼리 문자열의 시작 |
| `q=abc` | q라는 이름에 abc라는 값을 전달 |
| `&` | 여러 쿼리 매개변수를 구분할 때 사용 |

이 URL은 경로와 쿼리의 모양을 설명하는 주석이다.

현재 read\_item 함수에는 q 매개변수가 선언되어 있지 않으므로 q를 처리하거나 검색에 사용하는 코드도 없다.

실제 중복 경로인 `/items/items/123?q=abc`로 요청해도 q에 따른 결과 변화 없이 같은 상품이 반환되는 것을 확인했다.

다음 합계 API의 price와 qty가 실제 함수에 연결된 쿼리 매개변수다.

### STEP 12. 퀴즈: 상품 가격과 수량으로 합계 계산 API 만들기

파일: `routers/items.py`

```py
@router.get("/order/{item_id}")
def sum_price(item_id: int, price: int = 1000, qty: int = 1):
    return {"sum_price": price * qty}
```

수업 문제는 상품 id, 가격, 수량을 입력받아 합계 금액을 반환하는 GET 라우터를 작성하는 것이다.

라우터 prefix가 `/items`이고 개별 경로가 `/order/{item_id}`이므로 최종 URL은 `/items/order/{item_id}`이다.

```txt
http://localhost:8000/items/order/1234?price=1000&qty=5
```

| 매개변수 | 전달 위치 | 타입 | 생략 시 |
| --- | --- | --- | --- |
| item\_id | 경로의 \{item\_id\} 자리 | int | 경로에 필요 |
| price | ? 뒤의 쿼리 문자열 | int | 1000 |
| qty | ? 뒤의 쿼리 문자열 | int | 1 |

함수의 단순 타입 매개변수 중 경로 문자열에 포함된 item\_id는 경로 매개변수로 처리된다.

경로에 없는 price·qty는 이 코드에서 쿼리 매개변수로 처리된다.

요청 예시에서는 1234, 1000, 5를 각각 읽고 가격 1000과 수량 5를 곱한다.

```json
{"sum_price": 5000}
```

응답의 sum\_price는 JSON의 키이고, 함수 이름 sum\_price는 요청을 처리하는 Python 함수 이름이다.

item\_id는 입력을 받아 검증하지만 함수 본문에서는 계산에 사용하지 않는다.

실제 상품 가격을 DB에서 찾거나 주문을 저장하는 기능이 아니라, 전달받은 숫자로 합계를 계산하는 실습이다.

### STEP 13. 쿼리 값을 생략했을 때 기본값 적용

Python 함수에서 배운 기본 매개변수 문법이 API의 생략 가능한 쿼리 값과 연결된다.

| 요청 경로 | 적용되는 price·qty | 응답 |
| --- | --- | --- |
| `/items/order/1234` | 1000 × 1 | `{"sum_price": 1000}` |
| `/items/order/1234?price=2500` | 2500 × 1 | `{"sum_price": 2500}` |
| `/items/order/1234?qty=3` | 1000 × 3 | `{"sum_price": 3000}` |
| `/items/order/1234?price=1000&qty=5` | 1000 × 5 | `{"sum_price": 5000}` |

명시적으로 전달한 값은 그 값을 사용하고, 생략한 값만 기본값을 사용한다.

OpenAPI에서도 price와 qty가 필수가 아니며 기본값이 각각 1000과 1인 것을 확인했다.

참고: [FastAPI Query Parameters](https://fastapi.tiangolo.com/tutorial/query-params/)

### STEP 14. 타입 검증과 값의 범위 검증은 구분하기

`price: int`, `qty: int`는 정수로 처리할 수 있는지를 검사한다.

따라서 price에 abc를 넣거나 qty에 1.5를 넣으면 422 검증 오류가 난다.

하지만 정수라고 해서 양수만 허용되는 것은 아니다.

| 요청값 | 실제 결과 | 해석 |
| --- | --- | --- |
| price=abc | 422, query의 price 오류 | 정수 변환 실패 |
| qty=1.5 | 422, query의 qty 오류 | 정수 변환 실패 |
| 경로 item\_id=abc | 422, path의 item\_id 오류 | 경로 값의 정수 변환 실패 |
| qty=0 | 200, 합계 0 | 0을 금지하는 조건이 없음 |
| qty=-5, price=1000 | 200, 합계 -5000 | 음수를 금지하는 조건이 없음 |

이 표는 정리 과정에서 현재 코드로 확인한 동작이며, 사용자에게 실제로 발생한 장애를 추가로 가정한 것은 아니다.

상품 가격·수량의 양수 제한은 아직 구현하지 않았고, 수업에서 사용하지 않은 검증 문법을 완료한 기능처럼 추가하지 않는다.

### 3차 업데이트 개요 — ddeecb9

13:50에 커밋한 「백앤드 수업 API 3차」를 2차 커밋 `b07bba7`과 비교했다.

변경 파일은 `models/item.py`와 `routers/items.py` 두 개다.

2차까지는 어떤 정수 id를 요청해도 고정 상품명을 반환했지만, 3차부터는 메모리에 준비한 상품이 있는지 먼저 확인한다.

| 항목 | 2차 | 3차 |
| --- | --- | --- |
| 상품 필드 | id, name | color 추가, name·color에 Field 설정 |
| 색상 범위 | 없음 | red·green·blue Enum |
| 초기 데이터 | 조회 때마다 고정 상품 객체 생성 | Item 모델로 상품 3개 준비 |
| 조회 저장소 | 없음 | id를 키로 쓰는 prod\_items 딕셔너리 |
| 없는 상품 | id가 정수이면 고정 상품 응답 | HTTPException으로 404 반환 |
| 문서 설명 | 기본 생성 설명 | summary에 개별 상품 조회 지정 |

### STEP 15. Enum으로 상품 색상의 허용값 정하기

파일: `models/item.py` — 새로 추가한 열거형

```py
from enum import Enum

class ItemColor(str, Enum):
    red = "red"
    green = "green"
    blue = "blue"
```

Enum은 이름이 붙은 선택값을 모아 정의하는 열거형이다.

여기서는 색상을 자유로운 문자열 대신 red·green·blue 중 하나로 표현하려고 사용했다.

`ItemColor.red`는 red라는 멤버이며 그 값은 문자열 `"red"`다.

`str`을 함께 상속한 형태로 문자열 값과 연결되는 선택 집합을 정의했다.

Enum 클래스를 정의하는 것만으로 모든 입력값을 검사하는 것은 아니다.

아래 Item 모델의 color 타입에 ItemColor를 연결했기 때문에 Pydantic이 모델을 만들 때 해당 선택값을 검증한다.

허용하지 않은 yellow로 모델을 만들면 검증 오류가 난다.

현재 API에 색상을 입력받는 POST나 color 쿼리 매개변수가 추가된 것은 아니다.

참고: [Python Enum](https://docs.python.org/3/library/enum.html)

### STEP 16. Field로 설명과 기본값을 지정하기

파일: `models/item.py`

```py
from pydantic import BaseModel, Field

class Item(BaseModel):
    id: int
    name: str = Field(description="상품명")
    color: ItemColor | None = Field(default=None, description="상품 색상")
```

| 표현 | 의미 |
| --- | --- |
| `name: str` | 상품명은 문자열 |
| `Field(description="상품명")` | 문서·스키마에 필드 설명 추가 |
| `ItemColor \| None` | 색상은 정의된 Enum 값 또는 None 허용 |
| `default=None` | color를 생략하면 None 사용 |
| `description="상품 색상"` | 색상 필드의 설명 |

name은 Field를 대입하는 모양이지만 기본값을 지정하지 않았으므로 여전히 필수다.

color는 None을 허용하는 타입과 생략 시 사용할 None 기본값이 함께 지정되어 있다.

None을 허용한다는 것과 매개변수를 생략할 수 있다는 것은 구분해야 한다.

이번 코드에서는 두 설정이 모두 적용된다.

복습용 비교 — 모델 객체를 만드는 예시:

```py
# 이 객체를 prod_items에 추가하는 코드는 아니다.
item = Item(id=4, name="Item D")
# item.color는 None

item = Item(id=4, name="Item D", color="red")
# color는 ItemColor.red로 검증·변환된다.
```

위 예제는 모델 생성 동작을 설명하기 위한 것이며, id=4 상품이 API 조회 목록에 저장됐다는 뜻은 아니다.

실제 초기 상품에는 모두 색상이 들어 있다.

OpenAPI에서 name·color의 설명, id·name의 필수 여부, 색상 Enum을 확인했다.

참고: [Pydantic Fields](https://docs.pydantic.dev/latest/concepts/fields/)

### STEP 17. 상품 목록을 ID 기준 딕셔너리로 변환

파일: `models/item.py`

```py
initial_items = [
    Item(id=1, name="Item A", color=ItemColor.red),
    Item(id=2, name="Item B", color=ItemColor.green),
    Item(id=3, name="Item c", color=ItemColor.blue),
]

prod_items: dict[int, Item] = {
    item.id: item for item in initial_items
}
```

처음에는 Item 객체 세 개를 리스트로 준비한다.

그다음 각 상품의 id를 키로, 상품 객체 자체를 값으로 갖는 딕셔너리를 만든다.

이렇게 구성하면 상품 id를 알고 있을 때 `prod_items[item_id]`로 해당 상품을 꺼낼 수 있다.

| 딕셔너리 키 | 저장된 상품 이름 | 색상 |
| --- | --- | --- |
| 1 | Item A | red |
| 2 | Item B | green |
| 3 | Item c | blue |

`dict[int, Item]`은 키가 정수이고 값이 Item 객체라는 타입 정보다.

중괄호 안의 `item.id: item`이 키와 값이며, 뒤의 for가 리스트의 상품을 하나씩 가져온다.

이 문법을 딕셔너리 컴프리헨션이라고 한다.

복습용 비교 — 같은 구성을 기존 반복문으로 풀어 쓰기:

```py
prod_items: dict[int, Item] = {}

for item in initial_items:
    prod_items[item.id] = item
```

두 코드는 같은 형태의 딕셔너리를 만드는 비교 예시이므로 하나씩 실행한다.

현재 prod\_items는 서버 프로세스 메모리에 있는 Python 딕셔너리다.

DB 테이블을 생성하거나 SQL로 조회한 것이 아니며, 프로세스를 새로 시작하면 파일에 적힌 초기 데이터로 다시 구성된다.

### STEP 18. 상품 존재 여부 확인과 HTTPException

파일: `routers/items.py`

```py
from fastapi import APIRouter, HTTPException
from models.item import Item, ItemColor, prod_items

router = APIRouter(prefix="/items", tags=["상품"])

@router.get("/items/{item_id}", summary="개별 상품 조회")
def read_item(item_id: int) -> Item:
    if item_id not in prod_items:
        raise HTTPException(status_code=404, detail="없는 아이템입니다.")
    return prod_items[item_id]
```

딕셔너리에서 `item_id not in prod_items`는 그 키가 없는지를 확인한다.

키가 없는데 바로 대괄호로 조회하면 정상 상품을 얻을 수 없으므로, 먼저 존재 여부를 판단하고 클라이언트에 알릴 오류 응답을 정했다.

실행 순서:

1. FastAPI가 경로의 item\_id를 정수로 변환·검증한다.
2. 정수 id가 prod\_items의 키로 있는지 확인한다.
3. 없으면 HTTPException을 raise하여 정상 처리 흐름을 중단한다.
4. 있으면 prod\_items\[item\_id\]의 Item 객체를 반환한다.
5. FastAPI가 응답 모델을 처리해 JSON으로 전달한다.

id가 1인 정상 요청의 실제 응답:

```json
{"id": 1, "name": "Item A", "color": "red"}
```

id가 123인, 데이터가 없는 요청의 실제 응답:

```json
{"detail": "없는 아이템입니다."}
```

없는 상품은 상태 코드 404이며, detail에 사용자에게 전달할 설명이 담긴다.

`raise HTTPException(...)`은 예외를 발생시켜 아래 return으로 진행하지 않게 하는 코드다.

예외 객체를 일반 데이터처럼 return하는 것과 구분한다.

이전 Python·JavaScript 수업의 오류 발생 개념을 HTTP 응답과 연결한 부분이다.

참고: [FastAPI Handling Errors](https://fastapi.tiangolo.com/tutorial/handling-errors/)

주석에는 DB 조회라고 적혀 있지만 실제 조회 대상은 prod\_items 딕셔너리다.

3차에서도 DB 연결을 구현한 것으로 기록하지 않는다.

또 prefix와 개별 경로에 `/items`가 각각 있어 실제 상품 조회 URL은 여전히 `/items/items/{item_id}`다.

### STEP 19. summary로 API 문서의 작업 설명 지정

```py
@router.get("/items/{item_id}", summary="개별 상품 조회")
```

summary는 이 경로가 어떤 작업인지 API 문서에 보여 줄 짧은 설명이다.

기존 tags가 여러 상품 API를 묶는 그룹 이름이라면, summary는 개별 API의 작업 설명이다.

Item의 Field description은 응답 데이터 안의 필드 설명이라는 점도 구분한다.

| 설정 | 적용 대상 | 이번 값 |
| --- | --- | --- |
| tags | 관련 API의 그룹 | 상품 |
| summary | 개별 API 작업 | 개별 상품 조회 |
| Field description | 데이터 필드 | 상품명, 상품 색상 |

이번에는 OpenAPI JSON에서 설명을 확인했으며 브라우저의 문서 화면은 별도로 조작하지 않았다.

summary나 description을 추가해도 URL이나 실제 상품 데이터가 자동으로 바뀌지는 않는다.

## 03. 검증 및 트러블슈팅

### 3-1. 수업 중 보고한 URL 파싱 오류

오늘 질문에 남긴 오류:

```txt
TypeError: Failed to execute 'fetch' on 'Window': Failed to parse URL from http://127.0.0.1:8000items/{item_id}
```

함께 제시했던 경로 선언에는 앞쪽 `/`가 빠진 `@app.get("items/{item_id}")`가 있었다.  
보고된 요청 주소는 포트 8000과 items 사이에도 `/`가 없고 매개변수 자리 문자열이 그대로 남아 있다.  
먼저 유효한 URL 형태와 경로 선언을 확인해야 하는 문제다.

당시 코드에 대한 수정 방향:

```py
# 경로 앞에 /를 붙인다.
@app.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id}
```

실제 요청 예시는 `http://127.0.0.1:8000/items/123`처럼 포트 뒤에 `/`를 넣고 구체적인 값을 사용한다.  
위 코드는 app에 직접 경로를 등록할 때의 예시다.  
현재처럼 prefix가 있는 router로 옮겼다면 아래 중복 경로 문제도 별도로 해결해야 한다.  
당시 브라우저에서 수정 후 요청이 성공했는지는 이번에 확인하지 않았다.

### 3-2. 정리 과정에서 확인한 /items 중복

**문제와 원인:** 1차 커밋의 상품 API가 `/items/items/{item_id}`로 등록되어 주석의 `/items/123` 요청은 404가 난다.  
prefix에 `/items`를 지정한 상태에서 개별 경로에도 다시 `/items`를 적었기 때문이다.

수정 전 — 저장소에 있는 코드:

```py
router = APIRouter(prefix="/items")

@router.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id}
```

수정 제안 — 메모리에서만 검증한 예제:

```py
router = APIRouter(prefix="/items")

@router.get("/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id}
```

공통 prefix는 유지하고 개별 경로에서 중복된 `/items`를 제거한다.  
그러면 최종 경로가 `/items/{item_id}`가 된다.  
로컬의 tags 설정을 함께 사용하더라도 이 원리는 같다.  
수정 제안은 검증했지만 실제 수업 파일을 수정하거나 수업 저장소에 커밋·푸시한 것은 아니다.

### 3-3. 1차 정리 과정에서 실제 실행한 검증

프로젝트의 가상환경에서 FastAPI TestClient를 사용해 8개의 GET 요청을 확인했다.  
수업 커밋의 `main.py`와 `items.py`를 Git에서 읽어 실행했으며, 제안 수정은 별도의 메모리 모듈에 적용했다.  
서버 포트를 열거나 DB에 요청하지 않았고 원본 파일도 변경하지 않았다.  
TestClient는 이번 정리에서 검증에 사용한 도구로, 오늘 수업에서 배웠다고 단정하지 않는다.

| 코드 상태 | 요청 | 실제 확인한 결과 |
| --- | --- | --- |
| 커밋 원문 | `GET /` | 200, `{"message": "Hello World"}` |
| 커밋 원문 | `GET /ping` | 200, `{"status": "pong"}` |
| 커밋 원문 | `GET /items/123` | 404, `{"detail": "Not Found"}` |
| 커밋 원문 | `GET /items/items/123` | 200, `{"item_id": 123}` |
| 커밋 원문 | `GET /items/items/abc` | 422, 정수 변환 검증 오류 |
| 수정 제안 | `GET /items/123` | 200, `{"item_id": 123}` |
| 수정 제안 | `GET /items/abc` | 422, 정수 변환 검증 오류 |
| 수정 제안 | `GET /items/items/123` | 404, 이전 중복 경로 제거 확인 |

추가로 `/openapi.json`에서 제목이 상품이고 등록 경로가 `/`, `/ping`, `/items/items/{item_id}`임을 확인했다.  
현재 로컬 코드의 tags 설정이 스키마에 들어간 것도 확인했다.  
검증 방법의 참고 자료는 [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/)이다.

### 3-4. 1차 작성 당시의 미확인 사항과 기록 범위

- 수업 종료 후의 마지막 커밋과 이후 추가 실습은 아직 반영하지 않았다.
- 이번 범위의 학습 근거는 푸시된 커밋과 로컬 코드이며 강사의 실제 영상·음성 설명은 미확인이다.
- 프로젝트 생성·설치 명령의 실제 터미널 원문은 미확인이라 재현용 명령으로 표시했다.
- 개발 서버를 직접 띄운 브라우저 `/docs` 실행과 사용자의 당시 오류 수정 완료 여부는 미확인이다.
- 경로 중복 수정안은 별도 검증만 했으며 원본 반영 전이다.
- POST·PUT·PATCH·DELETE, 상품 DB 조회, 인증, 배포는 이번 코드에 구현되어 있지 않다.

### 3-5. 2차 커밋의 실제 검증 결과

아래 결과는 `b07bba7`의 상품 모델·라우터·앱 코드를 읽어 FastAPI TestClient에서 실행한 기록이다.

12개 GET 요청과 OpenAPI 스키마를 확인했다.

서버 포트를 열거나 DB에 연결하지 않았으며 원본 코드를 수정하지 않았다.

앞선 3-3 표는 1차 커밋의 결과이고, 이 표가 2차 응답 형태를 보여 준다.

| 요청 | 상태 | 실제 확인한 결과 |
| --- | --- | --- |
| `/items/items/123` | 200 | id=123, name=기계식 키보드 |
| `/items/items/123?q=abc` | 200 | q에 따른 변경 없이 같은 상품 |
| `/items/123` | 404 | 중복 prefix 문제가 아직 남음 |
| `/items/order/1234?price=1000&qty=5` | 200 | sum\_price=5000 |
| `/items/order/1234` | 200 | 기본값 적용, sum\_price=1000 |
| `/items/order/1234?price=2500` | 200 | qty 기본값 적용, sum\_price=2500 |
| `/items/order/1234?qty=3` | 200 | price 기본값 적용, sum\_price=3000 |
| `/items/order/1234?price=abc&qty=5` | 422 | query.price 검증 오류 |
| `/items/order/1234?price=1000&qty=1.5` | 422 | query.qty 검증 오류 |
| `/items/order/abc?price=1000&qty=5` | 422 | path.item\_id 검증 오류 |
| `/items/order/1234?price=1000&qty=0` | 200 | sum\_price=0 |
| `/items/order/1234?price=1000&qty=-5` | 200 | sum\_price=-5000 |

OpenAPI에서는 상품 조회의 200 응답이 Item 스키마를 참조하고, id·name이 필수 필드임을 확인했다.

합계 API의 item\_id는 path, price·qty는 query로 등록되어 있었다.

상품 조회에는 q가 문서 매개변수로 등록되지 않았다.

문서의 상품 태그도 이제 2차 커밋에 포함된 설정이다.

**2차 시점의 미검증·미구현 사항:** 실제 개발 서버의 브라우저 조작과 강의 영상·음성은 이번에도 확인하지 않았다.

DB 조회·주문 저장과 가격·수량의 양수 제한은 현재 코드에 없다.

상품 조회 경로의 `/items` 중복은 수정 제안 상태이며 2차 커밋에서도 해결되지 않았다.

### 3-6. 같은 커밋의 다른 파일 변경 구분

| 파일 | 함께 커밋된 변경 | 이번 기록에서의 취급 |
| --- | --- | --- |
| 03\_ML/kant\_ml/04\_knn.ipynb | 기존 KNN 노트북 수정 | 오늘 새 FastAPI 수업 내용으로 단정하지 않음 |
| 03\_ML/kant\_ml/05\_ml.ipynb | 로지스틱 회귀 실습 노트북 추가 | 별도 ML 자료가 함께 저장된 사실을 구분 |
| 04\_frontend/.gitignore | /movie-pick/ 추가 | Git 관리 대상 설정 변경 |
| 04\_frontend/kant-cafe/src/components/MenuCard.tsx | Menu 타입 import를 ../lib/cafeTypes로 수정 | 기존 프론트엔드 코드의 경로 정리 |

2차 커밋에는 총 7개 파일 변경이 있으나, 그중 FastAPI 기능 변화는 models 패키지 추가와 상품 라우터 수정이다.

다른 파일의 저장 시점만으로 해당 내용을 오늘 강사가 새로 설명한 수업이라고 기록하지 않았다.

- [2차 수업 커밋 b07bba7](https://github.com/murur/kant_study/commit/b07bba70660ac244ea83bfc97a5c59b5007592b1)
- [1차와 2차 변경 비교](https://github.com/murur/kant_study/compare/5c065162c5f5611639d408ca17313b4d8af7c274...b07bba70660ac244ea83bfc97a5c59b5007592b1)
- [2차 상품 모델](https://github.com/murur/kant_study/blob/b07bba70660ac244ea83bfc97a5c59b5007592b1/05_backend/fastapi-project/models/item.py)
- [2차 상품 라우터](https://github.com/murur/kant_study/blob/b07bba70660ac244ea83bfc97a5c59b5007592b1/05_backend/fastapi-project/routers/items.py)

### 3-7. 3차 커밋의 실제 검증 결과

`ddeecb9`의 모델·라우터·앱 코드를 읽어 TestClient로 변경된 상품 조회 요청 6개를 실행했다.

원본 파일은 수정하지 않았으며 실제 DB나 서버 포트에 연결하지 않았다.

| 요청 | 상태 | 실제 결과 |
| --- | --- | --- |
| `/items/items/1` | 200 | id=1, name=Item A, color=red |
| `/items/items/2` | 200 | id=2, name=Item B, color=green |
| `/items/items/3` | 200 | id=3, name=Item c, color=blue |
| `/items/items/123` | 404 | detail=없는 아이템입니다. |
| `/items/items/abc` | 422 | path의 item\_id 정수 변환 오류 |
| `/items/1` | 404 | detail=Not Found, 요청 경로가 미등록 |

3차의 `/items/items/123`은 등록된 API에 들어간 뒤 상품 데이터가 없어 발생하는 404다.

`/items/1`은 API 경로 자체가 일치하지 않아 발생하는 404다.

반면 abc의 422는 상품 존재 여부를 검사하기 전 입력 타입 변환에서 발생한다.

**2차와 결과가 달라진 부분:** 2차에서는 id=123도 고정된 기계식 키보드를 반환했지만, 3차에서는 준비된 상품 id가 1·2·3뿐이므로 123은 404를 반환한다.

앞선 3-5의 표는 2차 시점 결과로 보존한다.

모델 생성 검증도 별도로 실행했다.

| 모델 생성 조건 | 실제 결과 |
| --- | --- |
| id·name만 제공 | color는 None |
| color에 red 제공 | [ItemColor.red](http://ItemColor.red)로 처리 |
| color에 yellow 제공 | color 필드의 Enum ValidationError |
| name 생략 | name 필수 필드 ValidationError |

마지막 두 행은 Python에서 Item을 직접 생성한 결과다.

클라이언트가 색상을 입력하는 API가 아직 없으므로 해당 검증 오류를 실제 HTTP 요청의 422라고 기록하지 않는다.

OpenAPI에서는 개별 상품 조회 summary, 상품명·상품 색상 description, 필수 필드 id·name, 색상 선택값 red·green·blue를 확인했다.

합계 계산 함수는 이번 커밋에서 변경되지 않았으므로 2차 검증과 구분한다.

### 3-8. 3차 시점에 남은 확인 사항

- 상품 조회의 `/items` 중복 경로는 아직 남아 있다.
- 실제 저장소는 메모리 딕셔너리이며 DB 조회·상품 생성·변경·삭제는 이번 커밋에 없다.
- color의 입력 모델 검증과 HTTP 요청 검증을 구분해 복습한다.
- 가격·수량의 양수 제한은 2차와 마찬가지로 구현되지 않았다.
- 브라우저 문서 조작과 강의 영상·음성 확인은 이번 업데이트에서도 수행하지 않았다.
- [3차 수업 커밋 ddeecb9](https://github.com/murur/kant_study/commit/ddeecb90ac188350589a71e7851fe90bd0ff2c7a)
- [2차와 3차 비교](https://github.com/murur/kant_study/compare/b07bba70660ac244ea83bfc97a5c59b5007592b1...ddeecb90ac188350589a71e7851fe90bd0ff2c7a)
- [3차 상품 모델](https://github.com/murur/kant_study/blob/ddeecb90ac188350589a71e7851fe90bd0ff2c7a/05_backend/fastapi-project/models/item.py)
- [3차 상품 라우터](https://github.com/murur/kant_study/blob/ddeecb90ac188350589a71e7851fe90bd0ff2c7a/05_backend/fastapi-project/routers/items.py)

## 04. 복습 체크리스트

- [ ] FastAPI 앱 객체를 만드는 코드와 title 설정의 역할을 설명하기
- [ ] GET 요청의 메서드·경로·응답 본문을 구분하기
- [ ] root 함수가 반환한 Python 딕셔너리가 JSON 응답이 되는 흐름 설명하기
- [ ] 자료를 보지 않고 `/`와 `/ping` 경로 다시 작성하기
- [ ] URL에 포트·경로 구분자 `/`·실제 item\_id 값을 바르게 넣기
- [ ] APIRouter를 다른 파일에서 가져와 include\_router로 등록하기
- [ ] prefix와 개별 경로를 합쳐 최종 URL 계산하기
- [ ] `/items/123`을 의도한 상품 경로가 되도록 수정하고 실제 서버에서도 확인하기
- [ ] 입력을 123·abc로 바꾸어 200·422 차이 확인하기
- [ ] 없는 경로의 404와 입력 검증의 422 차이를 설명하기
- [ ] tags가 URL이 아닌 문서 그룹 설정이라는 점 설명하기
- [ ] 마지막 수업 커밋을 확인해 같은 날짜의 TIL에 추가하기

### 2차 추가 복습

- [ ] BaseModel을 상속한 Item 클래스를 직접 작성하기
- [ ] 입력 타입 item\_id: int와 반환 타입 -> Item의 차이 설명하기
- [ ] 모델 필드와 실제 JSON의 id·name을 연결하기
- [ ] 경로 매개변수와 쿼리 매개변수 구분하기
- [ ] price·qty를 각각 생략해 기본값 결과 확인하기
- [ ] 422 오류에서 path·query와 문제 필드를 찾아보기
- [ ] int 타입 검사와 양수 범위 제한의 차이 설명하기
- [ ] q가 주석에만 있고 실제 함수에 없는 상황 설명하기

### 3차 추가 복습

- [ ] ItemColor를 작성하고 Enum의 이름과 값 구분하기
- [ ] Field의 description과 default 역할 설명하기
- [ ] None 허용과 필드 생략 가능 여부의 차이 설명하기
- [ ] 리스트를 id 기준 딕셔너리로 변환하기
- [ ] 딕셔너리 컴프리헨션을 일반 for문으로 풀어 쓰기
- [ ] 존재하는 id와 없는 id로 상품 조회 결과 비교하기
- [ ] 경로 미등록 404·상품 없음 404·타입 검증 422 구분하기
- [ ] tags·summary·Field description의 적용 위치 구분하기

### 회고 및 다음 학습

오늘 코드에서 확인할 핵심은 서버가 URL을 받으면 어떤 함수를 실행하고 어떤 형태로 응답하는지 연결하는 과정이다.  
기존 프론트엔드에서 fetch로 요청하던 대상 API를 Python으로 직접 만들면서 클라이언트와 서버의 역할을 연결할 수 있다.

특히 파일을 분리할 때 prefix와 개별 경로의 조합을 확인해야 한다.  
함수 본문이 맞아도 최종 URL이 다르면 요청이 해당 함수에 도달하지 않는다.  
다음 복습에서는 현재 상품 경로를 정리한 뒤 숫자와 문자열을 번갈아 요청하고, API 문서에 표시된 경로와 실제 응답을 함께 확인한다.  
아래 체크리스트의 완료 여부는 직접 복습한 뒤 표시한다.

### 참고 자료와 변경 근거

- [오늘 수업 커밋 5c06516](https://github.com/murur/kant_study/commit/5c065162c5f5611639d408ca17313b4d8af7c274)
- [수업 커밋 직전과 변경 비교](https://github.com/murur/kant_study/compare/94eb6b40a4a85f5e9c75d5fa07e96e178d666264...5c065162c5f5611639d408ca17313b4d8af7c274)
- [main.py](https://github.com/murur/kant_study/blob/5c065162c5f5611639d408ca17313b4d8af7c274/05_backend/fastapi-project/main.py)
- [상품 라우터 items.py](https://github.com/murur/kant_study/blob/5c065162c5f5611639d408ca17313b4d8af7c274/05_backend/fastapi-project/routers/items.py)
- [pyproject.toml](https://github.com/murur/kant_study/blob/5c065162c5f5611639d408ca17313b4d8af7c274/05_backend/fastapi-project/pyproject.toml)
- [FastAPI First Steps](https://fastapi.tiangolo.com/tutorial/first-steps/)
- [FastAPI Path Parameters](https://fastapi.tiangolo.com/tutorial/path-params/)
- [FastAPI Bigger Applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/)
- [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/)

이전 학습: [2026-12-29 TIL | OPICK 관리자 공통 CSS·최종 시연·회고](../../Projects/OPICK/2026-12-29_admin-css-final-demo-retrospective.md)

