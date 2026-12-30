# 2026-11-11 TIL | Python 객체지향 쇼핑몰 장바구니

## 01. 학습 개요

- **학습일:** 2026-11-11
- **분류:** Python/Basics
- **핵심 키워드:** Product, Cart, Coupon, 딕셔너리, sum, 상속
- **한 줄 요약:** 상품·장바구니·쿠폰 클래스를 분리하고 재고·수량·합계·배송비의 역할을 학습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

---

---

### PART 1. 프로젝트 이해하기

#### 1. 오늘의 학습 목표

- 클래스를 파일별로 분리하는 이유 설명하기

- 클래스 변수와 인스턴스 변수 구분하기

- 딕셔너리로 상품과 수량 연결하기

- `get()`, `items()`, `del`, `clear()` 이해하기

- `sum()`으로 상품 금액 계산하기

- 재고 감소와 장바구니 초기화 이해하기

- 상속과 오버라이딩을 쿠폰에 적용하기

#### 2. 프로젝트 파일 구조

```txt
shopping-cart/
├── main.py
├── product.py
├── cart.py
└── coupon.py
```

각 파일의 역할이 분리되어 있다.

`Product`는 상품 정보를 관리하고, `Cart`는 상품과 수량을 관리하며, `Coupon`은 할인 기능을 담당하도록 설계했다.

현재 `main.py`는 전체 기능을 연결하지 않은 기본 실행 파일이다.

#### 3. 클래스와 인스턴스의 관계

클래스는 객체의 데이터와 동작을 정의한다.

인스턴스는 클래스를 통해 실제 생성한 객체이다.

```txt
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price

item = Product("텀블러", 15000)
```

`Product`는 클래스이고 `item`은 인스턴스다.

---

### PART 2. Product — 상품 관리

#### 4. Product 클래스와 초기화

```py
class Product:
    next_id = 1

    def __init__(self, name, price, stock):
        self.id = Product.next_id
        Product.next_id += 1

        self.name = name
        self.price = price
        self.stock = stock
```

##### 어떻게 동작할까?

새로운 상품이 생성될 때 이름, 가격, 재고를 저장한다.

클래스 변수 `next_id`를 이용하여 상품 번호도 순서대로 부여한다.

##### 왜 `self`를 사용할까?

각 상품이 자신의 정보를 개별적으로 저장하기 위해서다.

#### 5. 클래스 변수와 인스턴스 변수

| 클래스 변수 | 인스턴스 변수 |
| --- | --- |
| 클래스에서 공유 | 객체마다 개별 보유 |
| `Product.next_id` | `self.name` |
| 상품 번호 생성에 사용 | 상품 정보 저장 |

##### 복습 질문

Q. 상품을 새로 생성할 때마다 ID가 증가하는 이유는?

A. `Product.next_id += 1`로 클래스 변수를 증가시키기 때문이다.

#### 6. 품절 확인과 문자열 출력

```txt
def is_sold_out(self):
    return self.stock == 0
```

재고가 0이면 `True`를 반환한다.

```txt
def __str__(self):
    stock_text = "품절" if self.is_sold_out() else f"재고 {self.stock}개"

    return f"{self.id}: {self.name:<10} {self.price:>8} {stock_text}"
```

##### 핵심 문법

`__str__()`은 객체를 문자열로 표현할 때 사용된다.

`A if 조건 else B`는 조건에 따라 값을 선택한다.

`<10`, `>8`은 출력할 문자열의 정렬 형식을 지정한다.

---

### PART 3. Cart — 장바구니 관리

#### 7. 딕셔너리로 장바구니 구현하기

```txt
class Cart:
    def __init__(self):
        self.items = {}
```

##### 왜 리스트가 아니라 딕셔너리일까?

상품 객체와 수량을 연결해서 저장하기 위해서다.

```txt
{
    상품A: 2,
    상품B: 3
}
```

상품별 수량을 조회하거나 수정하기에 적합하다.

#### 8. 상품 추가와 재고 확인

```txt
in_cart_qty = self.items.get(product, 0)

extra_qty = product.stock - in_cart_qty
```

##### 코드 해석

`get(product, 0)`은 상품이 이미 장바구니에 있다면 수량을 반환하고, 없다면 0을 반환한다.

`extra_qty`는 재고에서 장바구니에 담긴 수량을 뺀 값이다.

##### 왜 필요한가?

동일한 상품을 여러 번 추가했을 때 재고를 초과하지 않도록 하기 위해서다.

##### 주의할 점

현재는 재고 초과 검증이 있지만, 요청 수량이 양의 정수인지 검사하는 로직도 추가해야 한다.

#### 9. 상품 삭제

```txt
if product not in self.items:
    print("장바구니에 해당 상품이 없습니다.")
    return

if qty >= self.items[product]:
    del self.items[product]
else:
    self.items[product] -= qty
```

##### 핵심 문법

- `not in`: 상품이 존재하지 않는지 검사
- `del`: 딕셔너리 항목 삭제
- `=`: 수량 감소

##### 알아둘 점

수량을 일부만 제거할 수도 있고, 상품 전체를 장바구니에서 삭제할 수도 있다.

#### 10. 상품 합계 계산

```txt
def subtotal(self):
    return sum(p.price * q for p, q in self.items.items())
```

##### 코드 분석

`self.items.items()`는 딕셔너리의 상품과 수량을 가져온다.

`p.price * q`는 상품 가격과 수량을 곱한다.

`sum()`은 모든 계산 금액을 더한다.

##### 반복문으로 다시 작성해 보기

```txt
def subtotal(self):
    total = 0

    for product, qty in self.items.items():
        total += product.price * qty

    return total
```

두 코드의 계산 목적은 같다.

##### 꼭 기억하기

제너레이터 표현식을 이용하면 합계 계산을 간결하게 표현할 수 있다.

#### 11. 배송비와 최종 금액

```txt
def shipping(self):
    if self.is_empty():
        return 0

    return 0 if self.subtotal() >= 30_000 else 3_000
```

상품 합계가 30,000원 이상이면 배송비가 무료다.

그보다 적으면 배송비 3,000원이 발생한다.

```txt
def total(self):
    return self.subtotal() + self.shipping()
```

최종 결제 금액은 상품 합계와 배송비를 더한 값이다.

#### 12. 결제 처리

```txt
def chechout(self):
    if self.is_empty():
        return

    self.show()

    for p, q in self.items.items():
        p.stock -= q

    self.items.clear()
```

##### 처리 순서

1. 장바구니 확인
2. 상품 금액 출력
3. 구매 수량만큼 재고 감소
4. 장바구니 초기화

##### 왜 `clear()`를 사용할까?

결제가 완료된 상품을 장바구니에서 모두 제거하기 위해서다.

##### 주의할 점

현재 메서드 이름 `chechout()`은 오타로 보인다. 일반적인 이름은 `checkout()`이다.

또한 실제 결제 서비스와 연결된 것은 아니다. 학습용 재고 처리 로직이다.

---

### PART 4. Coupon — 쿠폰 관리

#### 13. 부모 클래스와 상속

```txt
class Coupon:
    def __init__(self, name):
        self.name = name

    def discount_amount(self, total):
        return 0
```

모든 쿠폰이 공통된 이름과 할인 계산 메서드를 가지도록 설계했다.

#### 14. 정률 할인 쿠폰

```txt
class PercentCoupon(Coupon):
    def __init__(self, rate, max_discount):
        super().__init__("10% 할인 쿠폰")
        self.rate = rate
        self.max_discount = max_discount

    def discount_amount(self, total):
        pass
```

##### 핵심 개념

`PercentCoupon(Coupon)`은 부모 클래스 상속을 의미한다.

`super().__init__()`은 부모의 초기화 메서드를 호출한다.

`discount_amount()`는 부모 메서드를 재정의하는 구조다.

**현재 할인 로직은 미완성이다.**

##### 추가 실습

`rate`를 `0.1`처럼 표현한다면 다음과 같이 구현할 수 있다.

```txt
def discount_amount(self, total):
    discount = total * self.rate
    return min(discount, self.max_discount)
```

최대 할인 금액을 넘지 않도록 `min()`을 사용한다.

#### 15. 정액 할인 쿠폰

```txt
class FixedCoupon(Coupon):
    def __init__(self, amount, min_total):
        super().__init__("{min_totasl}만원이상 {amount}원 할인쿠폰")
        self.amount = amount
        self.min_total = min_total

    def discount_amount(self, total):
        pass
```

현재 코드에서 확인할 점:

- 문자열에 `f`가 빠져 있다.
- `min_totasl`은 오타로 보인다.
- 할인 계산은 미완성이다.

##### 추가 실습

```txt
def discount_amount(self, total):
    if total >= self.min_total:
        return min(self.amount, total)

    return 0
```

최소 구매 금액 조건을 만족할 때만 정해진 금액을 할인한다.

#### 16. 메서드 오버라이딩

`PercentCoupon`과 `FixedCoupon`은 모두 `discount_amount()`를 가진다.

그러나 실제 할인 계산 방법은 달라질 수 있다.

이처럼 같은 메서드 이름을 사용하면서 각 자식 클래스가 다른 동작을 구현하도록 재정의하는 것을 **오버라이딩**이라고 한다.

---

### PART 5. 복습과 정리

#### 17. 새롭게 배운 Python 문법

| 문법 | 설명 |
| --- | --- |
| `__init__()` | 인스턴스 초기화 |
| `__str__()` | 객체의 문자열 표현 |
| `self` | 현재 인스턴스 참조 |
| `.get()` | 딕셔너리에서 값 조회 |
| `.items()` | 딕셔너리 키와 값 조회 |
| `del` | 항목 삭제 |
| `.clear()` | 딕셔너리 비우기 |
| `sum()` | 합계 계산 |
| `super()` | 상속 관계의 메서드 접근 |
| `pass` | 실행할 동작이 없는 명령문 |
| `__name__` | 모듈이 직접 실행됐는지 구분하는 데 활용 |

#### 18. 주의해야 할 부분

- 상품 재고가 음수로 설정되지 않도록 검사하기

- 장바구니에 0개나 음수를 담지 못하게 하기

- 상품을 제거할 때 음수 입력 방지하기

- `chechout` 이름 수정하기

- 쿠폰 문자열 포맷팅 오류 확인하기

- `pass`로 남은 메서드 구현하기

- 다른 파일에서 `cart.py`를 import할 때 테스트 코드가 자동 실행되지 않도록 하기

#### 19. 복습 문제

**Q1. 클래스 변수와 인스턴스 변수는 어떻게 다를까?**

클래스 변수는 클래스에서 공유하고, 인스턴스 변수는 객체마다 개별적으로 저장한다.

**Q2.** **`.get(product, 0)`****은 어떤 의미일까?**

딕셔너리에 상품이 있으면 저장된 수량을 반환하고 없으면 0을 반환한다.

**Q3.** **`sum()`****을 사용한 이유는?**

각 상품의 가격과 수량을 곱한 금액을 모두 합산하기 위해서다.

**Q4.** **`self.items.clear()`****는 왜 사용할까?**

결제 후 장바구니에 담긴 항목을 모두 제거하기 위해서다.

**Q5.** **`pass`****가 있는 메서드를 호출하면 어떻게 될까?**

해당 메서드에서 실행할 동작이 없으므로 명시적인 반환값이 없다면 `None`을 반환한다.

#### 20. 추가 실습

- 상품 가격과 재고 검증하기

- 장바구니에 음수 수량 입력해 보기

- 정률 쿠폰 할인 구현하기

- 정액 쿠폰 할인 구현하기

- 쿠폰 할인 후 최종 금액 계산하기

- `main.py`에 사용자 메뉴 만들기

- 결제 후 상품 재고 변화를 확인하는 테스트 작성하기

#### 21. 오늘의 회고

오늘은 Python 클래스를 활용하여 쇼핑몰의 상품과 장바구니 기능을 분리하는 방법을 학습했다.

특히 상품 객체를 딕셔너리의 키로 사용하고 수량을 저장하는 구조가 새로웠다.

또한 `sum()`과 제너레이터 표현식을 이용해 상품 합계를 계산하고, 배송비와 결제 처리까지 연결하는 과정을 살펴봤다.

쿠폰 기능은 아직 완성되지 않았지만 상속과 메서드 오버라이딩이 실제 프로그램에서 어떻게 사용되는지 이해할 수 있는 예제였다.

앞으로는 미완성된 할인 계산 기능을 직접 구현하고, 잘못된 입력을 처리하는 방법도 함께 연습해야겠다.

## 03. 검증 및 트러블슈팅

원문에는 쿠폰 구현이 미완성으로 기록되어 있다. 결제 이전 재고 확인과 결제 후 재고 변화·초기화를 별도로 확인한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 딕셔너리로 상품과 수량을 연결하고 동일 상품을 한 번 더 담아 본다.
- [ ] 정률·정액 쿠폰의 단위와 할인 적용 전후 합계를 계산한다.
- [ ] 재고가 부족하면 담기 또는 결제를 막고, 성공한 경우만 재고가 차감되는지 확인한다.
