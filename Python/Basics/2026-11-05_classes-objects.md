# 2026-11-05 TIL | Python 클래스·인스턴스와 장바구니

## 01. 학습 개요

- **학습일:** 2026-11-05
- **분류:** Python/Basics
- **핵심 키워드:** class, self, __init__, 객체, 메서드
- **한 줄 요약:** 클래스와 인스턴스의 관계를 이해하고 은행 계좌·상품·장바구니에 적용했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 클래스와 인스턴스

클래스는 데이터와 그 데이터를 다루는 동작을 묶는다. 수업에서 클래스가 붕어빵 틀이라면, 클래스를 호출해 만든 각각의 객체가 인스턴스라는 비유로 배웠다.

```py
class User:
    def __init__(self, name):
        self.name = name

    def show(self):
        return f"회원 이름: {self.name}"

user_a = User("손흥민")
user_b = User("이강인")
print(user_a.show())       # 회원 이름: 손흥민
print(user_b.name)         # 이강인
print(user_a is user_b)    # False
```

- `__init__`은 인스턴스를 만들 때 호출되어 초기 상태를 설정한다.
- `self`는 메서드를 호출한 인스턴스다. 이 예제에서 `ser_a.show()`는 `User.show(user_a)`와 같은 방식으로 동작한다.
- `name`은 매개변수이고 `self.name`은 인스턴스 속성이다. `show()`는 문자열을 반환하고, 화면 출력은 바깥의 `print()`가 맡는다.
- `type(user_a)`로 타입을 확인할 수 있다. `is`는 두 이름이 같은 객체를 참조하는지 비교하며, `id()`는 객체가 살아 있는 동안 유지되는 식별값을 반환한다. 숫자 자체는 실행마다 달라질 수 있다. [Python 클래스](https://docs.python.org/3/tutorial/classes.html) · [Python 데이터 모델](https://docs.python.org/3/reference/datamodel.html)

### 객체마다 다른 상태

모니터 예제에서는 외부의 `id(monitor)`와 `display_info()` 안의 `id(self)`가 일치했다. 메서드가 같은 객체를 받고 있다는 점을 확인할 수 있다. 원본 구조에서는 `display_info()`를 호출한 뒤 해상도와 크기 속성이 생긴다. 생성 직후에도 쓸 속성이라면 `__init__`에서 초기화한다.

스마트폰 예제는 두 객체가 각각 50%에서 시작한다. 아이폰을 30씩 두 번 충전하면 80%, 100%가 되고, 갤럭시는 20과 30을 더하면 70%, 100%가 된다. 충전 상한은 100%다. 별도 검증에서는 한 휴대폰만 충전했을 때 다른 휴대폰이 50%를 유지하는 것도 확인했다.

### 은행 계좌 실습

`owner`와 `balance`를 속성에 저장하고 `deposit()`, `withdraw()`로 잔액을 변경했다. `f"{amount:,}"`는 숫자를 천 단위 쉼표가 있는 문자열로 표현한다.

#### 출금 초안과 강사 코드 비교

내 초안은 주석으로 남아 있었다.

```py
def withdraw(self, me):
    self.balance < me
    print("잔액이 부족합니다")
```

비교식은 참 또는 거짓을 계산하지만 값을 저장하거나 분기에 사용하지 않는다. 그래서 다음 줄은 잔액과 관계없이 실행되고, 잔액도 그대로다. 이번 정리에서 잔액 100,000원에 20,000원을 요청해 같은 동작을 재현했다.

강사 코드는 비교식을 `if`의 조건으로 옮겨 부족할 때만 안내하고 `return`으로 메서드를 끝낸다. 충분하면 잔액을 차감한다.

```py
def withdraw(self, amount):
    if self.balance < amount:
        print("잔액 부족")
        return 0
    self.balance -= amount
    print(f"{amount:,} 출금 처리")
    return self.balance
```

| 작업 | 처리 후 잔액 |
| --- | --- |
| 계좌 생성 | 100,000원 |
| 500,000원 입금 | 600,000원 |
| 1,000,000원 출금 시도 → 잔액 부족 | 600,000원 |
| 200,000원 출금 | 400,000원 |
| 300,000원 출금 | 100,000원 |

추가로 전액 출금이 성공하는 것도 확인했다. 원본 방식에서는 **출금 실패**와 **출금 성공 후 잔액 0원**의 반환값이 모두 0이다. 후속 실습에서는 실패에 `None`을 사용하거나 성공 여부와 잔액을 함께 반환해 구분할 수 있다. 거래액 0 이하를 거부하는 규칙도 복습 과제로 남겼다.

#### 객체 하나와 리스트에 든 객체 출력

- `print(account_a)`는 `str(account_a)`에 해당하는 문자열을 사용한다. 수업 코드에서는 `__str__`이 예금주와 잔액을 반환한다.
- `print([account_a, account_c])`는 리스트 안 요소를 표현할 때 각 객체의 `__repr__` 결과를 사용한다. 수업에서는 두 특수 메서드가 같은 문구를 반환하도록 했다. [Python 문자열 표현 규칙](https://docs.python.org/3/reference/datamodel.html#object.__repr__)

### 상품과 장바구니

`Item`은 상품명과 가격을 보관한다. `ShoppingCart`는 상품 객체들을 리스트에 넣고 빼는 역할을 맡는다. `self.bucket = []`을 `__init__`에서 실행해 장바구니마다 별도의 리스트를 만든다.

```py
class Item:
    def __init__(self, name, price):
        self.name = name
        self.price = price

class ShoppingCart:
    def __init__(self):
        self.bucket = []

    def add_item(self, item):
        self.bucket.append(item)

    def remove_item(self, item):
        self.bucket.remove(item)

    def show_items(self):
        return self.bucket
```

초코파이·새우깡·빅파이를 넣고 같은 `item_b` 객체를 꺼낸 결과를 확인했다.

```txt
초코파이 5000
빅파이 2000
```

`remove()`는 일치하는 첫 요소를 제거하고, 일치하는 요소가 없으면 `ValueError`를 발생시킨다. 현재 `Item`에는 값 기반 동등성 비교가 없으므로 이름과 가격이 같아도 새로 만든 객체를 넘기면 기존 항목과 일치하지 않는다. 또 `show_items()`는 내부 리스트를 그대로 반환한다. 호출자가 목록을 바꾸지 못하도록 하려면 리스트의 복사본을 반환하는 방법을 복습해 볼 수 있다.

### 복습 체크리스트

- [ ] `ser_a.show()`에서 `self`가 가리키는 객체 설명하기
- [ ] 두 스마트폰 중 하나만 충전한 뒤 두 배터리 값을 확인하기
- [ ] 잔액보다 큰 금액·잔액과 같은 금액을 출금할 때 상태 변화 비교하기
- [ ] 출금 실패와 성공 후 0원을 호출부에서 구분해 보기
- [ ] 장바구니 두 개를 만들어 한쪽에만 상품 추가하기
- [ ] 남은 상품의 합계를 반환하는 `total_price()` 작성하기. 이번 목록의 예상 합계는 **7,000원**

### 전체 실습 코드

```py
class User:
    def __init__(self, name):
        self.name = name

    def show(self):
        return f"회원 이름: {self.name}"

class Monitor:
    def display_info(self):
        self.resolution = "1920X1080"
        self.size = "27인치"
        print(f"해상도: {self.resolution}, 크기: {self.size}, 객체 ID: {id(self)}")

class SmartPhone:
    def __init__(self, model):
        self.model = model
        self.battery = 50

    def charge(self, amount):
        self.battery += amount
        if self.battery >= 100:
            self.battery = 100
            print(f"배터리 충전 완료 : {self.battery}%")
        else:
            print(f"배터리 충전중 ... : {self.battery}%")

class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance

    def __str__(self):
        return f"예금주 : {self.owner}, 잔액 : {self.balance}"

    def __repr__(self):
        return f"예금주 : {self.owner}, 잔액 : {self.balance}"

    def deposit(self, amount):
        self.balance += amount
        print(f"{amount:,} 입금완료 / 잔액 : {self.balance:,}원")

    def withdraw(self, amount):
        if self.balance < amount:
            print("잔액 부족")
            return 0
        self.balance -= amount
        print(f"{amount:,} 출금 처리")
        return self.balance

class ShoppingCart:
    def __init__(self):
        self.bucket = []

    def add_item(self, item):
        self.bucket.append(item)

    def remove_item(self, item):
        self.bucket.remove(item)

    def show_items(self):
        return self.bucket

class Item:
    def __init__(self, name, price):
        self.name = name
        self.price = price

if __name__ == "__main__":
    user_a = User("손흥민")
    user_b = User("이강인")
    print(user_a.show(), user_b.show(), user_a is user_b, sep="\n")

    monitor = Monitor()
    print(id(monitor))
    monitor.display_info()

    phone_a = SmartPhone("아이폰")
    phone_b = SmartPhone("갤럭시")
    print(phone_a.model)
    phone_a.charge(30)
    phone_a.charge(30)
    print(phone_b.model)
    phone_b.charge(20)
    phone_b.charge(30)

    account_a = BankAccount("이재현", 100_000)
    print(account_a)
    account_a.deposit(500_000)
    account_a.withdraw(1_000_000)
    print(f"잔액 : {account_a.withdraw(200_000):,}")
    print(f"잔액 : {account_a.withdraw(300_000):,}")
    print([account_a, BankAccount("홍길동", 200_000)])

    cart = ShoppingCart()
    item_a = Item("초코파이", 5000)
    item_b = Item("새우깡", 3000)
    item_c = Item("빅파이", 2000)
    for item in (item_a, item_b, item_c):
        cart.add_item(item)
    cart.remove_item(item_b)
    for item in cart.show_items():
        print(item.name, item.price)
```

## 03. 검증 및 트러블슈팅

계좌마다 독립된 잔액과 객체 목록의 출력 방식에 주의한다. 원문 실습 결과와 추가 테스트를 구분한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 서로 다른 두 계좌를 생성해 한 계좌 출금 후 다른 잔액을 확인한다.
- [ ] __init__과 self가 하는 역할을 한 문장씩 설명한다.
- [ ] 장바구니에 상품을 추가한 뒤 하나만 제거하고 목록을 출력한다.
