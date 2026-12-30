# 2026-11-03 TIL | Python 딕셔너리·집합·조건문·반복문

## 01. 학습 개요

- **학습일:** 2026-11-03
- **분류:** Python/Basics
- **핵심 키워드:** dict, set, if, range, while, continue
- **한 줄 요약:** 키 기반 조회와 중복 제거, 조건·반복을 조합해 회원 처리와 숫자 맞추기 게임을 학습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

1. 오늘 배운 내용
2. 딕셔너리: 키로 값을 찾는 자료구조
3. 집합: 중복 제거와 집합 연산
4. 조건문: 실행 순서와 들여쓰기
5. for와 range — “이해가 안됨” 메모 복습
6. while, break, continue
7. 종합 실습: 활성 회원과 VIP 포인트
8. 숫자 맞추기 게임: 범위 경고 뒤 처리가 계속됨
9. 추가 오류 예시 — 사용자의 실제 경험 아님
10. 복습 과제와 정답
11. 오늘의 정리

---

### 1. 오늘 배운 내용

| 자료 | 핵심 주제 |
| --- | --- |
| chapter04 | 딕셔너리 조회·수정·삭제, 집합 연산, 중복 제거 |
| chapter05 | if/elif/else, 참·거짓 판정, for/range, while, break/continue, 중첩 반복 |
| chapter06 | 회원 조건 필터링·누적, 숫자 맞추기 게임·입력 검증 |

전날 리스트·튜플에 데이터를 담는 방법을 배웠다면, 이번에는 이름표인 키로 값을 찾고 조건에 맞는 데이터만 처리하는 방법으로 이어진다.

### 2. 딕셔너리: 키로 값을 찾는 자료구조

딕셔너리는 키와 값을 연결한다. 같은 키로 다시 할당하면 값을 덮어쓰며, 서로 다른 키가 같은 값을 가질 수 있다. Python 3.7 이상에서는 삽입 순서를 보장한다. 키는 해시 가능한 객체여야 하며 문자열·정수 등이 대표적이다. 리스트는 키로 쓸 수 없다.

```py
user_info = {"name": "student", "age": 28}
print(user_info["age"])  # 28
user_info["age"] = 30     # 수정
user_info["role"] = "Tutor"  # 추가
del user_info["role"]     # 삭제
age = user_info.pop("age")  # 값을 반환하며 삭제
print(age)               # 30
```

`del`은 메서드가 아니라 문(statement)이다. `pop()`은 딕셔너리의 메서드다.

#### 조회와 포함 검사

```py
menu = {"coffee": 4000, "tea": 4500}
print(list(menu.keys()))    # ['coffee', 'tea']
print(list(menu.values()))  # [4000, 4500]
print(list(menu.items()))   # [('coffee', 4000), ('tea', 4500)]
print("coffee" in menu)     # True: 기본 검사는 키 대상
print(4000 in menu)         # False
print(4000 in menu.values())  # True
print(sum(menu.values()))   # 8500
```

정확한 메서드 이름은 소문자 `keys()`, `values()`, `items()`다. 이 메서드는 리스트 자체가 아닌 뷰를 반환한다. 딕셔너리는 위치 인덱스로 접근하는 자료구조가 아니다. `d[0]`은 첫 항목이 아니라 **키 0**을 찾는다. 첫 키를 순서로 꺼내려면 수업처럼 `list(menu.keys())[0]`을 쓸 수 있다.

#### `[]`와 `get()`의 차이

```py
print(menu.get("cake", 5000))  # 5000
print(menu.get("cake"))        # None
print(menu.get("coffee", 0))   # 4000
print("cake" in menu)          # False
```

없는 키에 `menu["cake"]`로 접근하면 `KeyError`가 발생한다. `get()`은 키가 없을 때 기본값을 반환하며 항목을 추가하지 않는다. 키가 있고 그 값이 `None`이면 `get(key, 기본값)`도 `None`을 반환한다.

### 3. 집합: 중복 제거와 집합 연산

```py
print(set([1, 2, 2, 3]))  # 요소는 1, 2, 3
print(type({}))           # <class 'dict'>
print(type(set()))        # <class 'set'>
s = {1, 2}
s.add(2)      # 이미 있는 값은 중복 추가되지 않음
s.add(5)
s.remove(1)  # 없는 요소라면 KeyError
s.discard(20)  # 없어도 오류가 나지 않음
```

집합은 요소의 순서를 보장하지 않는다. 인덱스로 접근하지 않으며, 출력 순서를 정답으로 고정하면 안 된다. 집합 요소도 해시 가능해야 한다.

```py
a = {1, 2, 3}
b = {3, 4, 5}
print(a & b)  # 교집합: {3}
print(a | b)  # 합집합: 요소 1, 2, 3, 4, 5
print(a - b)  # 차집합: 요소 1, 2
```

#### 중복 제거 목적에 맞게 선택

```py
raw = ["b", "a", "b", "c"]
unique = set(raw)                   # 중복 제거, 순서 보장 없음
first_seen = list(dict.fromkeys(raw))  # ['b', 'a', 'c']
alphabetical = sorted(set(raw))     # ['a', 'b', 'c']
```

수업의 이메일 중복 제거도 같은 원리다. `list(set(raw))`로 바꾸어도 원래 순서가 복원되지 않는다. 최초 등장 순서 유지와 정렬은 서로 다른 요구다.

### 4. 조건문: 실행 순서와 들여쓰기

```py
score = 95
if score >= 80:
    print("B")
elif score >= 90:
    print("A")
```

저장 출력은 `B`다. `if/elif`는 위에서부터 검사하고 처음 참인 분기만 실행한다. 90점 이상이 A라면 높은 조건부터 검사해야 한다.

```py
if score >= 90:
    print("A")
elif score >= 80:
    print("B")
else:
    print("C")
```

이 비교는 수업 예제에 이미 들어 있으며, 사용자가 겪은 별도 오류라고 덧붙이지 않는다. 조건마다 독립적인 `if`를 쓰면 여러 분기가 실행될 수 있다.

- `if cart:`: 비어 있지 않은 리스트는 참, 빈 리스트는 거짓으로 판정한다. `0`, `None`, 빈 문자열·딕셔너리·집합도 거짓으로 판정한다.
- `is_login and has_permission`: 둘 다 참으로 판정될 때 실행한다.
- `"성인" if age >= 20 else "미성년자"`: 수업 예제의 조건 표현식이다. 여기서 20은 코드에 정한 기준이다.
- `pass`: 아무 일도 하지 않는 자리 표시자다. 다음 반복으로 넘어가는 `continue`와 다르다.
- 들여쓰기가 끝나면 해당 블록 밖이다. 수업의 `temp = 20` 예제에서 블록 밖 `print("프로그램 종료")`는 조건이 거짓이어도 실행된다.

### 5. for와 range — “이해가 안됨” 메모 복습

`for`는 리스트·문자열 등의 요소를 차례대로 가져온다. 딕셔너리를 그대로 반복하면 키를 가져오고, `items()`로 반복하면 키·값을 함께 풀어 담을 수 있다.

```py
menu = {"아아": 4000, "홍차": 4500}
for name, price in menu.items():
    print(f"{name}: {price}")
```

#### `range(1, 6, 2)`를 풀어 보기

원본 chapter05에는 이 코드 옆에 `# 이해가 안됨`이라는 메모가 있다.

`range(start, stop, step)`에서 시작은 1, 종료 경계는 6, 증가량은 2다. 종료 경계는 포함하지 않는다.

| 단계 | 후보 값 | 6 미만인가? | 처리 |
| --- | --- | --- | --- |
| 1 | 1 | 예 | 1 출력 |
| 2 | 3 | 예 | 3 출력 |
| 3 | 5 | 예 | 5 출력 |
| 4 | 7 | 아니오 | 종료 |

따라서 결과는 `1, 3, 5`다. 6에서 2를 빼는 계산이 아니라 **1부터 2씩 더하면서 경계 전에 멈추는 규칙**이다.

```py
print(list(range(5)))        # [0, 1, 2, 3, 4]
print(list(range(1, 6, 2)))   # [1, 3, 5]
print(list(range(5, 0, -2)))  # [5, 3, 1]
```

`range`는 리스트 자체가 아니다. `print(range(5))`는 `range(0, 5)`라는 범위 표현을 보여 주고 `list()`로 변환하면 값들을 볼 수 있다. 증가량은 0일 수 없으며, 음수 증가량일 때는 반대 방향의 경계를 사용한다. [공식 range 설명](https://docs.python.org/3/tutorial/controlflow.html#the-range-function)

### 6. while, break, continue

```py
num = 1
while num <= 3:
    print(num)
    num += 1
```

조건이 참인 동안 반복한다. `num += 1`이 없다면 조건이 계속 참으로 남아 무한 반복할 수 있다.

| 문법 | 역할 |
| --- | --- |
| `break` | 가장 가까운 반복문 하나를 종료 |
| `continue` | 이번 반복의 나머지를 건너뛰고 다음 반복으로 이동 |
| `pass` | 아무 동작 없이 다음 코드로 진행 |

```py
for num in range(1, 6):
    if num % 2 == 0:
        continue
    print(num)  # 1, 3, 5
```

중첩 구구단 예제에서 내부 `y == 6`의 `break`는 내부 반복만 끝낸다. 이후 바깥 `x`가 3이 되고, 바깥의 `if x == 3: break`가 실행된다. 그래서 원본 출력은 2단의 1\~5 곱셈만 남는다. `break` 하나가 모든 반복을 끝내는 것은 아니다.

Python의 1 증가에는 `try_count += 1`을 쓴다. `try_count++`는 문법 오류이며 `++try_count`는 증가가 아니라 단항 `+` 두 번이다. 원본 주석의 `++` 표현은 Python 증가 문법으로 해석하지 않는다.

### 7. 종합 실습: 활성 회원과 VIP 포인트

원본의 회원 목록은 딕셔너리를 담은 리스트다. 각 회원에서 `active`가 참인 경우에만 활성 회원 수를 늘리고, 그중 VIP만 포인트를 합산한다.

```py
active_user_count = 0
total_vip_points = 0
for user in user_database:
    if user["active"]:
        active_user_count += 1
        if user["level"] == "VIP":
            total_vip_points += user["point"]
```

| 회원 | 활성 | 등급 | 활성 수 누적 대상 | VIP 포인트 합산 |
| --- | --- | --- | --- | --- |
| 손흥민 | True | VIP | 예 | 15,000 |
| 김민재 | False | Gold | 아니오 | 0 |
| 조규성 | True | VIP | 예 | 12,000 |
| 이강인 | True | Gold | 예 | 0 |
| 홍명보 | False | Bronze | 아니오 | 0 |

검증 결과: **전체 활성 회원 3명 / 활성 VIP 포인트 27,000점**. 원본 저장 출력과 재실행 결과가 일치한다.

현재 코드의 활성 수에는 등급 제한이 없다. 따라서 활성 Bronze 회원을 추가하면 활성 수는 증가하지만 쿠폰 메시지와 VIP 포인트는 늘지 않는다. 또한 “쿠폰이 발행되었습니다”는 `print()` 메시지이며, 실제 외부 쿠폰 발급 기능을 호출한 코드는 아니다.

#### 전체 회원 처리 코드

아래 코드를 별도 Python 파일이나 노트북 셀에 복사해 실행한다.

```py
# 회원 데이터
user_database = [
    {"name": "손흥민", "level": "VIP", "active": True, "point": 15000},
    {"name": "김민재", "level": "Gold", "active": False, "point": 9000},
    {"name": "조규성", "level": "VIP", "active": True, "point": 12000},
    {"name": "이강인", "level": "Gold", "active": True, "point": 8000},
    {"name": "홍명보", "level": "Bronze", "active": False, "point": 1000}
]

# VIP 포인트 누적 변수
total_vip_points = 0
# 현재 활성 회원 수
active_user_count = 0

print("=== 마케팅 대상 활성 VIP 및 Gold 회원 결과")

for user in user_database:
    # 활성화 된 고객 필터링 active
    if user["active"]:
        # 활성 회원수 누적
        active_user_count += 1

        if user["level"] == "VIP":
            total_vip_points += user["point"]

            print(f"[VIP 등급] {user['name']} 회원님에게 VIP 쿠폰이 발행되었습니다")
        elif user["level"] == "Gold":
            print(f"[Gold 등급] {user['name']} 회원님에게 Gold 쿠폰이 발행되었습니다")

print(f"전체 활성 회원 수 : {active_user_count}명")
print(f"활성 VIP 포인트 누적 : {total_vip_points}점")
```

### 8. 숫자 맞추기 게임: 범위 경고 뒤 처리가 계속됨

#### 원본에서 확인한 근거

원본 chapter06에는 사용자가 적은 답변과 주석 처리한 강사 답안이 나란히 있다. 저장 출력에는 범위 경고 다음에 `Up!`이 이어진다. 당시 입력값은 파일에 남아 있지 않다.

원본 코드는 범위 밖 숫자에 경고만 출력하고, 아래의 `try_count += 1`과 정답 비교를 계속 실행한다.

```py
if user_number > 100:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")
elif user_number < 1:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")

try_count += 1
# 아래에서 정답과 비교
```

#### 이번 작성 과정에서 재현한 조건

테스트에서 정답을 5로 고정하고 입력을 `0 → q`로 공급했다. 원본에서는 범위 경고 후 `Up!`이 출력되고 `try_count`가 1이 되었다. 사용자의 당시 입력이 0이었다는 뜻은 아니다.

#### 수정 제안: 두 분기 구조를 유지하고 continue 추가

```py
if user_number > 100:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")
    continue
elif user_number < 1:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")
    continue

try_count += 1
```

사용자가 작성한 두 조건 자체는 범위를 검사할 수 있다. 핵심 누락은 \*\*잘못된 입력의 이후 처리를 건너뛰는 `continue`\*\*다. 강사 답안처럼 하나로 합칠 수도 있다.

```py
if user_number <= 0 or user_number > 100:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")
    continue
```

강사 답안은 원본에서는 주석이어서 실행되지 않는다. 이번 산출물의 수정본은 TIL 작성 중 제안·검증한 코드이며 원본 노트북에 적용한 상태는 아니다.

> 🖼️ 이미지 위치: 함께 제공한 continue-flow.png를 이곳에 첨부한다. 코드 흐름 설명용 이미지이며 실제 실행 화면은 아니다.

#### 입력 처리 순서

1. `input()`으로 문자열을 받는다.
2. `q`라면 `break`로 종료한다.
3. `isdecimal()`이 거짓이면 숫자 안내 후 `continue`한다.
4. `int()`로 변환하고 1\~100 범위를 검사한다. 범위 밖이면 안내 후 `continue`한다.
5. 유효 시도만 횟수를 늘리고 Up/Down/정답을 판단한다.

`random.randint(1, 100)`은 양 끝을 포함한다. [random 공식 문서](https://docs.python.org/3/library/random.html#random.randint)

원본의 `isdecimal()` 검사는 `-1`, `1.5`, 공백이 있는 `5`를 숫자 입력으로 통과시키지 않는다. 음수 입력은 범위 검사 전에 숫자 안내를 받는다. 반면 `0`, `101`은 정수 변환 후 범위 검사를 받는다. 현재 수정본은 이 입력 정책을 유지했다. `isdecimal()`은 ASCII 0\~9만 검사하는 함수는 아니므로 문자 정책을 더 엄격하게 정하는 것은 후속 과제로 둔다.

#### 수정본 검증

정답 5로 고정한 별도 테스트다. 실제 게임 실행에서는 원래 난수 기능을 사용한다.

| 입력 순서 | 기대 결과 | 유효 시도 |
| --- | --- | --- |
| `0 → q` | 범위 안내, 힌트 없이 종료 | 0 |
| `101 → q` | 범위 안내, 힌트 없이 종료 | 0 |
| `abc → q` | 숫자 안내 후 종료 | 0 |
| `-1 → q` | 숫자 안내 후 종료 | 0 |
| 빈 입력 → `q` | 숫자 안내 후 종료 | 0 |
| `5` | 정답 | 1 |
| `1 → 100 → 5` | Up → Down → 정답 | 3 |
| `q` | 즉시 종료 | 0 |

**작성 과정의 별도 검증: 8개 시나리오 통과.** 사용자 본인의 복습 완료와는 구분한다.

#### 전체 게임 수정 제안 코드

아래는 별도 검증한 수정본이다. 원본 파일에 직접 반영한 상태는 아니다. 실행 후 안내에 따라 숫자 또는 q를 입력한다.

```py
# TIL 작성 중 제안한 수정본. 원본 노트북은 변경하지 않음.
import random # 난수 발생을 위한 모듈 임포트

# 1~100 사이의 난수 발생
number = random.randint(1, 100)
number

# 시도 횟수
try_count = 0

# 타이틀
print("="*45)
print("컴퓨터가 1부터 100사이의 숫자를 생성했습니다.")
print("="*45)

# 메인 루프
while True:
    user_input = input("컴퓨터의 숫자를 맞춰보세요 (1 ~ 100): ")

    if user_input == "q":
        print(f"게임을 종료합니다. 정답은 {number}였습니다.")
        break

    if not user_input.isdecimal():
        print("숫자만 입력해주세요.")
        continue

    user_number = int(user_input)

   # 강사님 질문은 1~100 숫자 제외 하고 다른 숫자를 넣었을때 나오는 결과값을 만들어라
   # 원본 답변 구조 유지 + TIL 복습용 continue 추가
    if user_number > 100:
        print("1 ~ 100 사이의 숫자만 입력해주세요.")
        continue
    elif user_number < 1:
        print("1 ~ 100 사이의 숫자만 입력해주세요.")
        continue

    # 강사님 정답
    # if user_number <= 0 or user_number > 100:
    #    print("1 ~ 100 사이의 숫자만 입력해주세요.")
    #    continue

    # 시도 횟수 증가
    try_count += 1 # try_count++, ++try_count

    # 입력값과 정답을 비교
    if user_number < number:
        print("Up! 더 큰 수 입니다.")
    elif user_number > number:
        print("Down 더 작은 수 입니다.")
    else:
        print(f"정답입니다. {try_count}회 만에 성공했습니다.")
        break # 정답일 경우 무한 루프 탈출
```

### 9. 추가 오류 예시 — 사용자의 실제 경험 아님

- 없는 키에 `menu["cake"]`: `KeyError`. 기본값이 필요하면 `get()` 사용.
- 없는 요소에 `s.remove(20)`: `KeyError`. 없어도 괜찮은 삭제는 `discard()` 사용.
- `range(1, 6, 0)`: `ValueError`. 증가량을 0이 아닌 값으로 지정.

이 세 항목은 문법 이해용 예시이며 원본 노트북에 발생한 예외 로그는 없다. 게임 문제는 예외가 아니라 의도와 다른 흐름이 실행되는 로직 문제다.

### 10. 복습 과제와 정답

결과를 먼저 예상한 후 실행한다. 완료 표시는 직접 복습한 뒤 체크한다.

- [ ] `get("cake", 5000)` 실행 후 딕셔너리에 `cake`가 생기는가?
- [ ] `list(range(2, 10, 3))`와 `list(range(6, 0, -2))` 예상하기
- [ ] 중복 제거 시 순서 유지와 정렬의 차이를 예제로 설명하기
- [ ] 점수 79·80·89·90을 넣어 분기 경계를 확인하기
- [ ] 활성 Bronze 회원을 추가하면 활성 수·쿠폰·VIP 포인트가 어떻게 달라지는가?
- [ ] 정답을 5로 고정하고 `0, 101, abc, 1, 100, 5`를 순서대로 넣어 보기
- [ ] 원본 노트북의 범위 검사에 직접 수정 적용 후 커널 재시작·전체 실행하기

#### 정답과 확인 기준

- `get()`으로 키가 추가되지 않는다.
- range 결과: `[2, 5, 8]`, `[6, 4, 2]`
- 최초 순서 유지: `list(dict.fromkeys(...))`, 값 정렬: `sorted(set(...))`
- 점수 결과: B/A 기준 예제에서 79는 C, 80·89는 B, 90은 A
- 활성 Bronze를 하나 추가하면 활성 수 4, 기존 쿠폰 메시지 3개, VIP 합계 27,000점
- 수정본 유효 시도는 1·100·5의 3회. 잘못된 세 입력에는 힌트가 없어야 한다.

### 11. 오늘의 정리

자료구조를 선택하는 것뿐 아니라, 어떤 조건에서 어느 코드를 실행할지도 중요하다. 특히 안내 문구를 출력하는 것만으로 실행 흐름이 멈추지는 않는다. `range`의 경계와 `continue`가 건너뛰는 구간을 직접 따라가며 복습하겠다.

#### 근거 자료

- 사용자 제공 chapter04\~06 원본 노트북. 검토 당시 GitHub 연결은 404였으므로 로컬 제공본을 기준으로 작성했다.
- [딕셔너리·집합·문자열 메서드 공식 설명](https://docs.python.org/3/library/stdtypes.html)
- [조건문·반복문 공식 설명](https://docs.python.org/3/tutorial/controlflow.html)
- 작성 과정의 검증: Python 3.15.2, 원본 코드 순차 실행 및 수정 게임의 입력 시나리오 8종 확인.

### 나의 복습 메모

- 직접 다시 실행한 날짜: 아직 기록하지 않음
- 혼자 설명할 수 있게 된 개념: 복습 후 작성
- 여전히 헷갈리는 부분: 복습 후 작성
- 실제로 발생한 오류와 해결 결과: 발생한 경우에만 작성

### 상세 학습 순서

1. 오늘 배운 내용
2. 딕셔너리: 키로 값을 찾는 자료구조
   - 조회와 포함 검사
   - `[]`와 `get()`의 차이
3. 집합: 중복 제거와 집합 연산
   - 중복 제거 목적에 맞게 선택
4. 조건문: 실행 순서와 들여쓰기
5. for와 range — “이해가 안됨” 메모 복습
   - `range(1, 6, 2)`를 풀어 보기
6. while, break, continue
7. 종합 실습: 활성 회원과 VIP 포인트
8. 숫자 맞추기 게임: 범위 경고 뒤 처리가 계속됨
   - 원본에서 확인한 근거
   - 문제 재현
   - 수정 제안: `continue` 추가
   - 입력 처리 순서
   - 수정본 검증
9. 추가 오류 예시
10. 복습 과제와 정답
11. 오늘의 정리

- 근거 자료

### 1. 오늘 배운 내용

| 자료 | 핵심 주제 |
| --- | --- |
| chapter04 | 딕셔너리 조회·수정·삭제, 집합 연산, 중복 제거 |
| chapter05 | if/elif/else, 참·거짓 판정, for/range, while, break/continue, 중첩 반복 |
| chapter06 | 회원 조건 필터링·누적, 숫자 맞추기 게임·입력 검증 |

전날 리스트·튜플에 데이터를 담는 방법을 배웠다면, 이번에는 이름표인 키로 값을 찾고 조건에 맞는 데이터만 처리하는 방법으로 이어진다.

### 2. 딕셔너리: 키로 값을 찾는 자료구조

딕셔너리는 키와 값을 연결한다. 같은 키로 다시 할당하면 값을 덮어쓰며, 서로 다른 키가 같은 값을 가질 수 있다. Python 3.7 이상에서는 삽입 순서를 보장한다. 키는 해시 가능한 객체여야 하며 문자열·정수 등이 대표적이다. 리스트는 키로 쓸 수 없다.

```py
user_info = {"name": "student", "age": 28}
print(user_info["age"])  # 28
user_info["age"] = 30     # 수정
user_info["role"] = "Tutor"  # 추가
del user_info["role"]     # 삭제
age = user_info.pop("age")  # 값을 반환하며 삭제
print(age)               # 30
```

`del`은 메서드가 아니라 문(statement)이다. `pop()`은 딕셔너리의 메서드다.

#### 조회와 포함 검사

```py
menu = {"coffee": 4000, "tea": 4500}
print(list(menu.keys()))    # ['coffee', 'tea']
print(list(menu.values()))  # [4000, 4500]
print(list(menu.items()))   # [('coffee', 4000), ('tea', 4500)]
print("coffee" in menu)     # True: 기본 검사는 키 대상
print(4000 in menu)         # False
print(4000 in menu.values())  # True
print(sum(menu.values()))   # 8500
```

정확한 메서드 이름은 소문자 `keys()`, `values()`, `items()`다. 이 메서드는 리스트 자체가 아닌 뷰를 반환한다. 딕셔너리는 위치 인덱스로 접근하는 자료구조가 아니다. `d[0]`은 첫 항목이 아니라 **키 0**을 찾는다. 첫 키를 순서로 꺼내려면 수업처럼 `list(menu.keys())[0]`을 쓸 수 있다.

#### `[]`와 `get()`의 차이

```py
print(menu.get("cake", 5000))  # 5000
print(menu.get("cake"))        # None
print(menu.get("coffee", 0))   # 4000
print("cake" in menu)          # False
```

없는 키에 `menu["cake"]`로 접근하면 `KeyError`가 발생한다. `get()`은 키가 없을 때 기본값을 반환하며 항목을 추가하지 않는다. 키가 있고 그 값이 `None`이면 `get(key, 기본값)`도 `None`을 반환한다.

### 3. 집합: 중복 제거와 집합 연산

```py
print(set([1, 2, 2, 3]))  # 요소는 1, 2, 3
print(type({}))           # <class 'dict'>
print(type(set()))        # <class 'set'>
s = {1, 2}
s.add(2)      # 이미 있는 값은 중복 추가되지 않음
s.add(5)
s.remove(1)  # 없는 요소라면 KeyError
s.discard(20)  # 없어도 오류가 나지 않음
```

집합은 요소의 순서를 보장하지 않는다. 인덱스로 접근하지 않으며, 출력 순서를 정답으로 고정하면 안 된다. 집합 요소도 해시 가능해야 한다.

```py
a = {1, 2, 3}
b = {3, 4, 5}
print(a & b)  # 교집합: {3}
print(a | b)  # 합집합: 요소 1, 2, 3, 4, 5
print(a - b)  # 차집합: 요소 1, 2
```

#### 중복 제거 목적에 맞게 선택

```py
raw = ["b", "a", "b", "c"]
unique = set(raw)                   # 중복 제거, 순서 보장 없음
first_seen = list(dict.fromkeys(raw))  # ['b', 'a', 'c']
alphabetical = sorted(set(raw))     # ['a', 'b', 'c']
```

수업의 이메일 중복 제거도 같은 원리다. `list(set(raw))`로 바꾸어도 원래 순서가 복원되지 않는다. 최초 등장 순서 유지와 정렬은 서로 다른 요구다.

### 4. 조건문: 실행 순서와 들여쓰기

```py
score = 95
if score >= 80:
    print("B")
elif score >= 90:
    print("A")
```

저장 출력은 `B`다. `if/elif`는 위에서부터 검사하고 처음 참인 분기만 실행한다. 90점 이상이 A라면 높은 조건부터 검사해야 한다.

```py
if score >= 90:
    print("A")
elif score >= 80:
    print("B")
else:
    print("C")
```

이 비교는 수업 예제에 이미 들어 있으며, 사용자가 겪은 별도 오류라고 덧붙이지 않는다. 조건마다 독립적인 `if`를 쓰면 여러 분기가 실행될 수 있다.

- `if cart:`: 비어 있지 않은 리스트는 참, 빈 리스트는 거짓으로 판정한다. `0`, `None`, 빈 문자열·딕셔너리·집합도 거짓으로 판정한다.
- `is_login and has_permission`: 둘 다 참으로 판정될 때 실행한다.
- `"성인" if age >= 20 else "미성년자"`: 수업 예제의 조건 표현식이다. 여기서 20은 코드에 정한 기준이다.
- `pass`: 아무 일도 하지 않는 자리 표시자다. 다음 반복으로 넘어가는 `continue`와 다르다.
- 들여쓰기가 끝나면 해당 블록 밖이다. 수업의 `temp = 20` 예제에서 블록 밖 `print("프로그램 종료")`는 조건이 거짓이어도 실행된다.

### 5. for와 range — “이해가 안됨” 메모 복습

`for`는 리스트·문자열 등의 요소를 차례대로 가져온다. 딕셔너리를 그대로 반복하면 키를 가져오고, `items()`로 반복하면 키·값을 함께 풀어 담을 수 있다.

```py
menu = {"아아": 4000, "홍차": 4500}
for name, price in menu.items():
    print(f"{name}: {price}")
```

#### `range(1, 6, 2)`를 풀어 보기

원본 chapter05에는 이 코드 옆에 `# 이해가 안됨`이라는 메모가 있다.

`range(start, stop, step)`에서 시작은 1, 종료 경계는 6, 증가량은 2다. 종료 경계는 포함하지 않는다.

| 단계 | 후보 값 | 6 미만인가? | 처리 |
| --- | --- | --- | --- |
| 1 | 1 | 예 | 1 출력 |
| 2 | 3 | 예 | 3 출력 |
| 3 | 5 | 예 | 5 출력 |
| 4 | 7 | 아니오 | 종료 |

따라서 결과는 `1, 3, 5`다. 6에서 2를 빼는 계산이 아니라 **1부터 2씩 더하면서 경계 전에 멈추는 규칙**이다.

```py
print(list(range(5)))        # [0, 1, 2, 3, 4]
print(list(range(1, 6, 2)))   # [1, 3, 5]
print(list(range(5, 0, -2)))  # [5, 3, 1]
```

`range`는 리스트 자체가 아니다. `print(range(5))`는 `range(0, 5)`라는 범위 표현을 보여 주고 `list()`로 변환하면 값들을 볼 수 있다. 증가량은 0일 수 없으며, 음수 증가량일 때는 반대 방향의 경계를 사용한다. [공식 range 설명](https://docs.python.org/3/tutorial/controlflow.html#the-range-function)

### 6. while, break, continue

```py
num = 1
while num <= 3:
    print(num)
    num += 1
```

조건이 참인 동안 반복한다. `num += 1`이 없다면 조건이 계속 참으로 남아 무한 반복할 수 있다.

| 문법 | 역할 |
| --- | --- |
| `break` | 가장 가까운 반복문 하나를 종료 |
| `continue` | 이번 반복의 나머지를 건너뛰고 다음 반복으로 이동 |
| `pass` | 아무 동작 없이 다음 코드로 진행 |

```py
for num in range(1, 6):
    if num % 2 == 0:
        continue
    print(num)  # 1, 3, 5
```

중첩 구구단 예제에서 내부 `y == 6`의 `break`는 내부 반복만 끝낸다. 이후 바깥 `x`가 3이 되고, 바깥의 `if x == 3: break`가 실행된다. 그래서 원본 출력은 2단의 1\~5 곱셈만 남는다. `break` 하나가 모든 반복을 끝내는 것은 아니다.

Python의 1 증가에는 `try_count += 1`을 쓴다. `try_count++`는 문법 오류이며 `++try_count`는 증가가 아니라 단항 `+` 두 번이다. 원본 주석의 `++` 표현은 Python 증가 문법으로 해석하지 않는다.

### 7. 종합 실습: 활성 회원과 VIP 포인트

원본의 회원 목록은 딕셔너리를 담은 리스트다. 각 회원에서 `active`가 참인 경우에만 활성 회원 수를 늘리고, 그중 VIP만 포인트를 합산한다.

```py
active_user_count = 0
total_vip_points = 0
for user in user_database:
    if user["active"]:
        active_user_count += 1
        if user["level"] == "VIP":
            total_vip_points += user["point"]
```

| 회원 | 활성 | 등급 | 활성 수 누적 대상 | VIP 포인트 합산 |
| --- | --- | --- | --- | --- |
| 손흥민 | True | VIP | 예 | 15,000 |
| 김민재 | False | Gold | 아니오 | 0 |
| 조규성 | True | VIP | 예 | 12,000 |
| 이강인 | True | Gold | 예 | 0 |
| 홍명보 | False | Bronze | 아니오 | 0 |

검증 결과: **전체 활성 회원 3명 / 활성 VIP 포인트 27,000점**. 원본 저장 출력과 재실행 결과가 일치한다.

현재 코드의 활성 수에는 등급 제한이 없다. 따라서 활성 Bronze 회원을 추가하면 활성 수는 증가하지만 쿠폰 메시지와 VIP 포인트는 늘지 않는다. 또한 “쿠폰이 발행되었습니다”는 `print()` 메시지이며, 실제 외부 쿠폰 발급 기능을 호출한 코드는 아니다.

실행 파일: examples/members.py (Notion 원본 참고)

```bash
python3 examples/members.py
```

### 8. 숫자 맞추기 게임: 범위 경고 뒤 처리가 계속됨

#### 원본에서 확인한 근거

원본 chapter06에는 사용자가 적은 답변과 주석 처리한 강사 답안이 나란히 있다. 저장 출력에는 범위 경고 다음에 `Up!`이 이어진다. 당시 입력값은 파일에 남아 있지 않다.

원본 코드는 범위 밖 숫자에 경고만 출력하고, 아래의 `try_count += 1`과 정답 비교를 계속 실행한다.

```py
if user_number > 100:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")
elif user_number < 1:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")

try_count += 1
# 아래에서 정답과 비교
```

#### 이번 작성 과정에서 재현한 조건

테스트에서 정답을 5로 고정하고 입력을 `0 → q`로 공급했다. 원본에서는 범위 경고 후 `Up!`이 출력되고 `try_count`가 1이 되었다. 사용자의 당시 입력이 0이었다는 뜻은 아니다.

#### 수정 제안: 두 분기 구조를 유지하고 continue 추가

```py
if user_number > 100:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")
    continue
elif user_number < 1:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")
    continue

try_count += 1
```

사용자가 작성한 두 조건 자체는 범위를 검사할 수 있다. 핵심 누락은 \*\*잘못된 입력의 이후 처리를 건너뛰는 `continue`\*\*다. 강사 답안처럼 하나로 합칠 수도 있다.

```py
if user_number <= 0 or user_number > 100:
    print("1 ~ 100 사이의 숫자만 입력해주세요.")
    continue
```

강사 답안은 원본에서는 주석이어서 실행되지 않는다. 이번 산출물의 수정본은 TIL 작성 중 제안·검증한 코드이며 원본 노트북에 적용한 상태는 아니다.

```mermaid
flowchart TD
    A[입력] --> B{종료 요청?}
    B -->|예| C[종료]
    B -->|아니오| D{유효한 숫자와 범위?}
    D -->|아니오| E[경고 후 continue]
    E --> A
    D -->|예| F[시도 횟수 및 정답 판정]
```

#### 입력 처리 순서

1. `input()`으로 문자열을 받는다.
2. `q`라면 `break`로 종료한다.
3. `isdecimal()`이 거짓이면 숫자 안내 후 `continue`한다.
4. `int()`로 변환하고 1\~100 범위를 검사한다. 범위 밖이면 안내 후 `continue`한다.
5. 유효 시도만 횟수를 늘리고 Up/Down/정답을 판단한다.

`random.randint(1, 100)`은 양 끝을 포함한다. [random 공식 문서](https://docs.python.org/3/library/random.html#random.randint)

원본의 `isdecimal()` 검사는 `-1`, `1.5`, 공백이 있는 `5`를 숫자 입력으로 통과시키지 않는다. 음수 입력은 범위 검사 전에 숫자 안내를 받는다. 반면 `0`, `101`은 정수 변환 후 범위 검사를 받는다. 현재 수정본은 이 입력 정책을 유지했다. `isdecimal()`은 ASCII 0\~9만 검사하는 함수는 아니므로 문자 정책을 더 엄격하게 정하는 것은 후속 과제로 둔다.

#### 수정본 검증

정답 5로 고정한 별도 테스트다. 실제 게임 실행에서는 원래 난수 기능을 사용한다.

| 입력 순서 | 기대 결과 | 유효 시도 |
| --- | --- | --- |
| `0 → q` | 범위 안내, 힌트 없이 종료 | 0 |
| `101 → q` | 범위 안내, 힌트 없이 종료 | 0 |
| `abc → q` | 숫자 안내 후 종료 | 0 |
| `-1 → q` | 숫자 안내 후 종료 | 0 |
| 빈 입력 → `q` | 숫자 안내 후 종료 | 0 |
| `5` | 정답 | 1 |
| `1 → 100 → 5` | Up → Down → 정답 | 3 |
| `q` | 즉시 종료 | 0 |

8개 시나리오 통과. 검증 로그 (Notion 원본 참고)

```bash
# 이 문서가 있는 폴더에서 실행
python3 examples/guess_game_fixed.py
python3 examples/check_game.py
```

### 9. 추가 오류 예시 — 사용자의 실제 경험 아님

- 없는 키에 `menu["cake"]`: `KeyError`. 기본값이 필요하면 `get()` 사용.
- 없는 요소에 `s.remove(20)`: `KeyError`. 없어도 괜찮은 삭제는 `discard()` 사용.
- `range(1, 6, 0)`: `ValueError`. 증가량을 0이 아닌 값으로 지정.

이 세 항목은 문법 이해용 예시이며 원본 노트북에 발생한 예외 로그는 없다. 게임 문제는 예외가 아니라 의도와 다른 흐름이 실행되는 로직 문제다.

### 10. 복습 과제와 정답

결과를 먼저 예상한 후 실행한다. 완료 표시는 직접 복습한 뒤 체크한다.

- [ ] `get("cake", 5000)` 실행 후 딕셔너리에 `cake`가 생기는가?
- [ ] `list(range(2, 10, 3))`와 `list(range(6, 0, -2))` 예상하기
- [ ] 중복 제거 시 순서 유지와 정렬의 차이를 예제로 설명하기
- [ ] 점수 79·80·89·90을 넣어 분기 경계를 확인하기
- [ ] 활성 Bronze 회원을 추가하면 활성 수·쿠폰·VIP 포인트가 어떻게 달라지는가?
- [ ] 정답을 5로 고정하고 `0, 101, abc, 1, 100, 5`를 순서대로 넣어 보기
- [ ] 원본 노트북의 범위 검사에 직접 수정 적용 후 커널 재시작·전체 실행하기

<details>
<summary>정답과 확인 기준</summary>

- `get()`으로 키가 추가되지 않는다.
- range 결과: `[2, 5, 8]`, `[6, 4, 2]`
- 최초 순서 유지: `list(dict.fromkeys(...))`, 값 정렬: `sorted(set(...))`
- 점수 결과: B/A 기준 예제에서 79는 C, 80·89는 B, 90은 A
- 활성 Bronze를 하나 추가하면 활성 수 4, 기존 쿠폰 메시지 3개, VIP 합계 27,000점
- 수정본 유효 시도는 1·100·5의 3회. 잘못된 세 입력에는 힌트가 없어야 한다.

</details>

### 11. 오늘의 정리

자료구조를 선택하는 것뿐 아니라, 어떤 조건에서 어느 코드를 실행할지도 중요하다. 특히 안내 문구를 출력하는 것만으로 실행 흐름이 멈추지는 않는다. `range`의 경계와 `continue`가 건너뛰는 구간을 직접 따라가며 복습하겠다.

## 03. 검증 및 트러블슈팅

원본 게임에서 범위 밖 숫자도 후속 처리되는 문제를 확인했다. 보완 예제는 continue로 건너뛰는 흐름을 구분한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] get()과 대괄호 조회, remove()와 discard()의 차이를 설명한다.
- [ ] range의 종료값과 증가량에 따라 결과를 먼저 예상한다.
- [ ] 0·101·문자·유효 숫자를 입력해 시도 횟수와 힌트 출력을 점검한다.
