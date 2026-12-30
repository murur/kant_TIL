# 2026-11-04 TIL | Python 함수·스코프와 가위바위보

## 01. 학습 개요

- **학습일:** 2026-11-04
- **분류:** Python/Basics
- **핵심 키워드:** def, 인수, return, scope, lambda, random
- **한 줄 요약:** 함수 정의·기본 인수·반환값·스코프를 학습하고 가위바위보 입력 검증과 승패 흐름을 실습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 함수와 인수

함수는 하나의 역할을 수행하는 코드를 이름으로 묶어 필요할 때 호출할 수 있게 해 준다. `print()`, `len()`, `sum()`은 내장 함수다. 사용자 정의 함수는 `def`로 만들고 이름에는 보통 `snake_case`를 쓴다.

```py
def say_hello(name, age=25, point=1000):
    print(f"안녕하세요. 저는 {name}입니다. 나이는 {age}살입니다.")
    print(f"초기 지급 {point}포인트가 지급되었습니다.")

say_hello("이재현", 30, 2000)
say_hello("이재현", point=2000)  # age는 기본값 25
```

`name`, `age`, `point`는 정의에 쓰인 **매개변수**이고, `"이재현"`, `30`, `2000`은 호출 시 전달한 **인수**다. 수업 예제처럼 일반 매개변수를 선언할 때 필수 매개변수를 먼저 쓰고 기본값을 가진 매개변수를 뒤에 쓴다.

```py
def add_all(*numbers):
    return sum(numbers)

def user_info(**data):
    for key, value in data.items():
        print(f"{key}: {value}")

print(add_all(1, 2, 3))           # 6
print(add_all(1, 2, 3, 4, 5))     # 15
print(add_all())                 # 0
user_info(name="스파르타", level=5, active=True)
```

- `numbers`는 추가 위치 인수를 튜플로 받고 `*data`는 추가 키워드 인수를 딕셔너리로 받는다. 수업 코드의 `add_all()`은 합계를 출력했고, 위 복습 예제는 반환값을 사용하는 형태로 바꿨다. [Python 함수 정의](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)

### 반환값과 계산 실습

`print()`는 화면에 표시하고 `return`은 함수를 끝내며 결과를 호출한 곳에 돌려준다. 명시적인 반환값 없이 끝나면 `None`을 반환한다.

```py
def calc_value(a, b):
    return a + b, a - b

plus, minus = calc_value(10, 5)
print(plus, minus)         # 15 5
print(calc_value(10, 5))   # (15, 5)

def get_average(*scores):
    if not scores:
        return 0
    return sum(scores) / len(scores)

print(get_average(80, 90, 100))          # 90.0
print(get_average(75, 80, 92, 100, 55))  # 80.4
print(get_average())                     # 0
```

- `return a + b, a - b`는 두 값을 담은 튜플 하나를 반환한다. `plus, minus = ...`는 그 튜플을 풀어 담는다.
- 평균 함수는 빈 튜플을 먼저 확인해 0으로 나누는 상황을 피한다. 점수가 없을 때 0을 반환하는 것은 이 예제에서 선택한 규칙이다.
- 원래 부호 판별 함수의 `else`에는 0도 들어간다. 양수·음수·0을 모두 분류하려면 `if number > 0`, `elif number < 0`, `else`로 나눈다.
- 미니 계산기에서 `input()`은 문자열을 받는다. 각 연산에 `int(a)`를 반복하기보다 입력마다 한 번 변환하면 된다. 문자 입력을 처리하려면 `ValueError`를 다루고, 0으로 나누는 경우는 별도 검사한다. 수업 코드의 `divide()`는 0일 때 문자열을 반환하므로 숫자 결과로 이어서 계산할 때는 반환 정책을 확인해야 한다.

### 변수 스코프

Python은 일반적인 이름 조회에서 지역(Local) → 둘러싼 함수(Enclosing) → 모듈 전역(Global) → 내장(Built-in) 순서로 이름을 찾는다. 전역 변수의 범위는 해당 모듈이다.

```py
value = "전역 데이터"

def outer_function():
    value = "지역 변수1"

    def inner_function():
        value = "지역 변수2"
        print(value)

    inner_function()
    print(value)

outer_function()
print(value)
```

출력은 `지역 변수2` → `지역 변수1` → `전역 데이터` 순서다. 함수 안에서 같은 이름에 값을 대입하면 지역 이름이 우선한다. 함수 내부에서 모듈의 변수를 읽기만 할 때는 보통 `global`이 필요 없다. `counter += 1`처럼 다시 할당하려면 `global counter`를 선언할 수 있다. 가위바위보 개선본에서는 점수를 `play()`의 지역 변수로 두었다.

### 람다와 강의 문제

`lambda x: x + 5`는 표현식 하나를 평가해 결과를 돌려주는 함수를 만든다.

```py
numbers = [1, 2, 3, 4, 5]
print(list(map(lambda x: x + 10, numbers)))          # [11, 12, 13, 14, 15]
print(list(filter(lambda x: x % 2 == 0, numbers)))   # [2, 4]
print([x + 10 for x in numbers])
print([x for x in numbers if x % 2 == 0])

players = [("손흥민", 95), ("김민재", 60), ("이강인", 80)]
print(sorted(players, key=lambda p: p[1]))
print(sorted(players, key=lambda p: p[1], reverse=True))
print(max(players, key=lambda p: p[1]))  # ('손흥민', 95)
```

`map()`은 각 요소를 변환하고, `filter()`는 조건에 맞는 **입력 요소**를 남긴다. 둘 다 반복자이므로 결과를 한 번에 표시할 때 `list()`로 변환했다. 정렬과 최댓값 예제에서는 두 번째 요소인 점수를 비교 기준으로 전달했다.

#### 강의 질문 · 제곱값 중 20 이상 고르기

```py
numbers = [2, 3, 4, 5, 6, 7]
squares = list(map(lambda n: n ** 2, numbers))
over_20 = list(filter(lambda n: n >= 20, squares))
print(squares)  # [4, 9, 16, 25, 36, 49]
print(over_20)  # [25, 36, 49]
```

- **내 답변의 제곱** `x * x`는 이 정수 목록에서 강사 예시의 `x ** 2`와 같은 결과를 만든다.
- **내 답변의 필터** `filter(lambda x: x * x >= 20, numbers)`는 원래 목록의 `[5, 6, 7]`을 남긴다. 문제에서 요구한 제곱값을 얻으려면 먼저 제곱한 목록을 필터에 전달한다.
- **강사 예시의 경계** `n > 20`과 `n >= 20`은 이번 데이터에서는 같은 결과다. 문구가 ‘20 이상’이므로 복습 코드에는 `>= 20`을 사용했다.

### 가위바위보 개발 과정

과제는 매 판 컴퓨터가 가위·바위·보 중 하나를 고르고, 플레이어가 번호를 입력하면 결과·누적 점수를 보여 준 뒤 재도전 여부를 받는 게임이다.

#### 1단계 · 번호 매핑과 난수 시도

처음에는 `{"가위": 1, "바위": 2, "보": 3}`를 만들고 `random.randint(choice)`로 컴퓨터 선택을 뽑으려 했다. `randint(a, b)`는 정수 하한과 상한을 받기 때문에 인수 하나로 호출하면 `TypeError`가 난다. 코드 검토에서 같은 호출로 재현했다. [Python random.randint](https://docs.python.org/3/library/random.html#random.randint)

초안의 판정은 내 번호를 3과만 비교했다. 이렇게 하면 상대가 무엇을 냈든 3은 비김으로 처리된다. 승·패 카운터도 판정 전에 둘 다 증가했다. 판정에는 **나와 컴퓨터의 선택 두 개**가 필요하고, 점수는 결과에 해당하는 쪽만 증가해야 한다.

#### 2단계 · 실제 승패 조합 추가

번호로 이름을 찾기 쉽게 `{1: "가위", 2: "바위", 3: "보"}`로 바꾸고 루프 안에서 매 판 `random.randint(1, 3)`을 호출했다. 같은 번호면 비기고, 가위-보·바위-가위·보-바위면 승리하는 조합을 명시했다. 카운터 증가도 각 결과 분기로 옮겼다.

그런데 `if user_number <= 3: continue`는 정상 입력 1·2·3에 모두 참이다. 유효한 번호를 넣으면 승패 판정 전에 다음 반복으로 넘어갔다.

#### 3단계 · 입력 조건 수정과 남은 실행 순서 문제

마지막 버전에서는 `user_input not in ("1", "2", "3")`으로 허용된 입력을 정확히 구분했고 승패 뒤 점수도 출력하도록 했다. 코드 순서를 검토하니 검사보다 먼저 `int(user_input)`과 `choice[user_number]`가 실행됐다.

| 입력 또는 흐름 | 마지막 버전에서 확인한 동작 | 개선본 |
| --- | --- | --- |
| `abc` | `int()`에서 `ValueError` | 문자열 상태에서 검사하고 재입력 |
| `4` | 딕셔너리에서 키 4를 찾다가 `KeyError` | 조회 전에 허용 번호인지 검사 |
| 무승부 | `continue`로 점수·재도전 문구를 건너뜀 | 점수는 그대로 두고 공통 출력 진행 |
| 재도전 | `print()`로 문구만 표시 | `input()`으로 yes/no를 받고 분기 |
| 마지막 `else` | 유효한 두 선택의 조합을 앞에서 모두 처리해 도달하지 않음 | 결과 출력과 종료 처리를 판정 밖으로 분리 |

`abc`와 `4`는 이번 정리에서 따로 재현한 입력이다. 제공된 코드에는 해당 입력을 수업 중에 실행한 로그가 없었다.

### 개선본 실행과 검증

정리 과정에서 작성한 개선본은 **입력 검증 → 숫자 변환 → 컴퓨터 선택 → 승패 판정 → 점수 표시 → 재도전** 순서로 처리한다. 오늘 배운 `return`을 적용해 `judge_round(player, computer)`가 승패를 반환하도록 분리했다.

```py
BEATS = {1: 3, 2: 1, 3: 2}

def judge_round(player, computer):
    if player == computer:
        return "비김"
    if BEATS[player] == computer:
        return "승리"
    return "패배"
```

`BEATS[3] == 2`는 보가 바위를 이긴다는 뜻이다. 사용자 입력을 검증한 후 1·2·3만 판정 함수로 넘긴다.

#### 실행용 전체 코드

아래 코드를 Python 파일로 저장해 실행한다.

```py
import random

CHOICES = {1: "가위", 2: "바위", 3: "보"}
BEATS = {1: 3, 2: 1, 3: 2}

def judge_round(player, computer):
    if player == computer:
        return "비김"
    if BEATS[player] == computer:
        return "승리"
    return "패배"

def play():
    wins = losses = 0
    print("=" * 40)
    print("        가위 / 바위 / 보 게임")
    print("=" * 40)

    while True:
        print("1. 가위 / 2. 바위 / 3. 보")
        answer = input("번호를 선택하세요. (q: 종료) ").strip().lower()
        if answer == "q":
            break
        if answer not in ("1", "2", "3"):
            print("1, 2, 3 중에서 선택해주세요.")
            continue

        player = int(answer)
        computer = random.randint(1, 3)
        result = judge_round(player, computer)
        if result == "승리":
            wins += 1
        elif result == "패배":
            losses += 1

        print("\n[게임 결과]")
        print(f"나: {CHOICES[player]}  vs  컴퓨터: {CHOICES[computer]}")
        print(f"=> {result}")
        print(f"\n현재 스코어  나 {wins} : {losses} 컴퓨터")

        while True:
            retry = input("다시 도전 (yes/no) : ").strip().lower()
            if retry in ("yes", "no"):
                break
            print("yes 또는 no를 입력해주세요.")
        if retry == "no":
            break

    print("게임을 종료합니다.")

if __name__ == "__main__":
    play()
```

정답을 고정한 **검증 예시**에서 플레이어가 3, 컴퓨터가 2를 선택하면 다음처럼 표시된다.

```txt
[게임 결과]
나: 보  vs  컴퓨터: 바위
=> 승리

현재 스코어  나 1 : 0 컴퓨터
다시 도전 (yes/no) : yes
```

Python 3.15.2에서 승·패·무승부 9개 조합을 검증했다. 문자·빈 입력·범위 밖 번호의 재입력, 무승부 후 점수 유지, 재도전의 잘못된 답 재입력, `no` 및 `q` 종료도 확인했다.

### 복습과 다음 과제

- [ ] `filter()`에 원래 목록을 넣을 때와 제곱 목록을 넣을 때 결과를 비교한다.
- [ ] `q`, `abc`, `4`, `3`이 입력 검사의 어느 분기를 통과하는지 설명한다.
- [ ] 플레이어 이름을 입력받아 승패 기록과 점수에 표시한다.
- [ ] 2승을 먼저 올리면 세트를 끝내는 규칙을 추가한다. 무승부를 정규 판수에 포함할지는 구현 전에 정한다.
- [ ] 각 판의 결과를 리스트에 저장하고 종료 시 순서대로 출력한다.
- [ ] 현재 연승과 최고 연승을 따로 기록한다. 비겼을 때 연승을 유지할지 정하고 검증한다.

추가 네 기능은 집에서 이어서 해볼 과제로 남겼다.

## 03. 검증 및 트러블슈팅

보완 실행 기록과 이후 과제를 구분한다. print는 표시, return은 호출한 곳에 값 전달이라는 차이에 집중한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 기본 인수 하나만 지정하는 호출을 작성하고 반환값과 출력값을 비교한다.
- [ ] 문자, 범위 밖 숫자, 종료 입력을 각각 검사한다.
- [ ] 2선승제, 승패 목록, 현재·최고 연승을 각각 독립 기능으로 확장해 본다.
