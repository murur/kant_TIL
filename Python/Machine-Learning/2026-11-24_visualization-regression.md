# 2026-11-24 TIL | 데이터 시각화·상관계수와 선형회귀

## 01. 학습 개요

- **학습일:** 2026-11-24
- **분류:** Python/Machine-Learning
- **핵심 키워드:** matplotlib, seaborn, scatter, correlation, LinearRegression, MAE/RMSE
- **한 줄 요약:** 매출 그래프, 주택 데이터 상관계수, 오피스텔 면적·가격 예측 및 회귀 평가를 학습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1. 월별 매출 선 그래프

```txt
import numpy as npimport pandas as pdimport seaborn as snsimport matplotlib.pyplot as plt# 맥 한글 폰트 설정plt.rcParams["font.family"] = "AppleGothic"fig, ax = plt.subplots(figsize=(6, 3))months = ["1월", "2월", "3월", "4월", "5월", "6월"]sales = [120, 135, 120, 160, 170, 192]ax.plot(months, sales, marker="o", label="매출")ax.set_title("My Mall 월 매출")ax.set_xlabel("월")ax.set_ylabel("매출(만원)")ax.legend()plt.show()
```

원본의 `매출(만워)` 오타를 `매출(만원)`으로 수정했다.

- **Figure**는 그래프 전체 캔버스다.
- **Axes**는 실제 그래프를 그리는 영역이다.
- `marker="o"`는 데이터 위치를 원으로 표시한다.
- `label`과 `legend()`는 범례를 만든다.

| 월 | 매출(만원) |
| --- | --- |
| 1월 | 120 |
| 2월 | 135 |
| 3월 | 120 |
| 4월 | 160 |
| 5월 | 170 |
| 6월 | 192 |

그래프에서는 3월에 매출이 감소한 뒤 6월까지 증가하는 흐름을 볼 수 있다.

### 2. 주택 데이터 탐색과 상관계수

#### CSV 불러오기

```txt
house = pd.read_csv("./datasets/usa_housing.csv")print(house.shape)house
```

```txt
(300, 10)
```

주택 300채의 기록과 컬럼 10개가 있다. 주요 컬럼은 가격 `Price`, 면적 `SquareFeet`, 건축 연도 `YearBuilt`, 범죄율 `CrimeRate`다.

상대 경로는 현재 작업 디렉터리를 기준으로 해석되므로 `datasets/usa_housing.csv`가 해당 위치에 있어야 한다.

#### 조건에 맞는 주택 선택하기

```txt
small = house[    (house["YearBuilt"] > 2015)    & (house["CrimeRate"] < 40)]small.shape
```

```txt
(10, 10)
```

**2015년보다 나중에 지어졌고 범죄율이 40 미만인 주택**은 10채다. 정확히 2015년이거나 범죄율이 40인 행은 제외된다.

#### 산점도와 상관계수 비교하기

```txt
plt.figure(figsize=(8, 4))plt.scatter(    house["SquareFeet"],    house["Price"],    alpha=0.4,    label="전체 300채")plt.scatter(    small["SquareFeet"],    small["Price"],    color="red",    s=50,    label="2015년 이후 건축·범죄율 40 미만")plt.xlabel("면적")plt.ylabel("가격")plt.legend()plt.show()print(    "전체 300채의 상관계수:",    round(house["SquareFeet"].corr(house["Price"]), 2))print(    "10채의 상관계수:",    round(small["SquareFeet"].corr(small["Price"]), 2))
```

범례는 원본보다 필터 조건을 구체적으로 적었다.

```txt
전체 300채의 상관계수: 0.08
10채의 상관계수: 0.89
```

전체에서는 면적과 가격의 선형 관계가 약하지만, 선택한 10채에서는 강한 양의 관계가 나타났다. **어떤 데이터를 선택했는지에 따라 상관계수가 달라질 수 있다.** 부분집합에서 나타난 관계를 전체에 그대로 적용할 수는 없다.

### 3. 오피스텔 데이터 생성과 저장

```txt
rng = np.random.default_rng(40)n = 200area = rng.uniform(20, 85, n)price = (    area * 450    + 5000    + rng.normal(0, 2500, n)).round(-1)special = rng.choice(n, 5, replace=False)price[special] += rng.uniform(15000, 25000, 5).round(-1)office = pd.DataFrame({    "area": area,    "price": price})office.describe().round(1)
```

기본 가격 생성식은 다음과 같다.

\\\[<br>price = 450 \\times area + 5000 + 잡음<br>\\\]

| 코드 | 의미 |
| --- | --- |
| `default_rng(40)` | 시드 40으로 난수 생성기 만들기 |
| `uniform(20, 85, n)` | 20 이상 85 미만의 면적 200개 생성 |
| `normal(0, 2500, n)` | 평균 0, 표준편차 2500의 잡음 생성 |
| `round(-1)` | 10 단위 반올림 |
| `choice(n, 5, replace=False)` | 중복 없이 특이매물 위치 5개 선택 |

같은 난수 생성 방식과 호출 순서를 유지해야 동일한 데이터를 재현할 수 있다.

| 통계 | area | price |
| --- | --- | --- |
| count | 200.0 | 200.0 |
| mean | 52.8 | 29138.4 |
| std | 18.6 | 9112.1 |
| min | 22.0 | 11400.0 |
| 25% | 37.4 | 21615.0 |
| 50% | 52.0 | 28965.0 |
| 75% | 67.4 | 36377.5 |
| max | 84.9 | 58460.0 |

이 데이터는 실습용 합성 데이터다. 코드에 면적과 가격의 현실 단위가 명시돼 있지 않아 임의로 평이나 만원을 붙이지 않았다.

#### CSV 저장하기

```txt
office.to_csv("./datasets/office.csv", index=False)
```

`index=False`는 인덱스를 별도 컬럼으로 저장하지 않는 옵션이다. 저장할 `datasets` 폴더가 있어야 한다.

#### 산점도 확인하기

```txt
plt.figure(figsize=(8, 5))plt.scatter(office["area"], office["price"], alpha=0.6)plt.title("오피스텔 시세 200건")plt.xlabel("면적")plt.ylabel("가격")plt.show()print("상관계수:", office["area"].corr(office["price"]))
```

```txt
상관계수: 0.8963336215680756
```

면적이 커질수록 가격도 높아지는 양의 관계가 나타난다. 잡음과 특이매물을 추가했기 때문에 모든 점이 하나의 직선에 놓이지는 않는다.

### 4. 선형회귀 모델 학습과 예측

#### 입력과 정답 만들기

```txt
from sklearn.linear_model import LinearRegressionX = office[["area"]]y = office["price"]model = LinearRegression()model.fit(X, y)print(f"기울기 w = {model.coef_[0]} 생성값: 450")print(f"절편 b = {model.intercept_} 생성값: 5000")
```

원본 출력 문구의 `정답`을 데이터의 **생성값**으로 표현했다.

```txt
기울기 w = 439.4587041713469 생성값: 450
절편 b = 5926.680580056123 생성값: 5000
```

`X`는 입력 면적이고 `y`는 예측할 가격이다.

- `office[["area"]]`는 200행 × 1열의 **DataFrame**이다.
- `office["price"]`는 길이 200의 **Series**다.
- `fit()`은 입력과 정답의 관계를 학습한다.

학습된 식은 다음과 같다.

\\\[<br>예측가격 \\approx 439.4587 \\times 면적 + 5926.6806<br>\\\]

잡음과 특이매물이 포함돼 있어 학습 계수는 원래 생성 계수와 차이가 났다.

#### 새로운 면적의 가격 예측하기

```txt
new = pd.DataFrame({"area": [33, 59]})model.predict(new).round(-1)
```

```txt
array([20430., 31850.])
```

| 입력 면적 | 예측 가격 |
| --- | --- |
| 33 | 20430 |
| 59 | 31850 |

학습할 때와 같은 컬럼명 `area`를 사용해 새 입력을 만들었다.

#### 회귀 직선 그리기

```txt
y_pred = model.predict(X)line = X.sort_values("area")line_pred = model.predict(line)plt.figure(figsize=(8, 5))plt.scatter(    office["area"], office["price"],    alpha=0.6, label="실제 시세")plt.plot(    line["area"], line_pred,    color="red", label="모델의 직선")plt.title("오피스텔 시세 200건 및 예측")plt.xlabel("면적")plt.ylabel("가격")plt.legend()plt.show()
```

`y_pred`는 학습에 사용한 데이터 전체의 예측값이다. 직선을 그릴 때는 면적을 정렬한 뒤 해당 순서로 예측했다. 원본에서 지정한 범례가 표시되도록 `plt.legend()`를 추가했다.

### 5. 회귀 평가 지표

```txt
from sklearn.metrics import (    mean_absolute_error,    mean_squared_error,    root_mean_squared_error,    r2_score)print(f"MAE = {mean_absolute_error(y, y_pred):,.0f}")print(f"MSE = {mean_squared_error(y, y_pred):,.0f}")print(f"RMSE = {root_mean_squared_error(y, y_pred):,.0f}")print(f"R_SCORE = {r2_score(y, y_pred):.3f}")
```

```txt
MAE = 2,493
MSE = 16,240,971
RMSE = 4,030
R_SCORE = 0.803
```

| 지표 | 의미 | 읽는 방법 |
| --- | --- | --- |
| MAE | 절대오차 평균 | 평균적으로 얼마나 틀리는지 확인 |
| MSE | 오차 제곱의 평균 | 큰 오차에 더 큰 영향을 받음 |
| RMSE | MSE의 제곱근 | 가격과 같은 단위로 오차 확인 |
| R² | 평균 예측 기준과 비교한 설명력 | 1에 가까울수록 좋으며 음수도 가능 |

원본 주석에는 R²가 `0~1`로 적혀 있지만 **R²는 음수가 될 수도 있다.** 또한 `0.803`을 정확도 80.3%라고 해석하면 안 된다.

이번 평가는 **모델을 학습한 데이터로 계산한 결과**다. 새로운 데이터에 대한 예측 성능은 아직 확인하지 않았다.

### 6. 특이매물의 영향 비교

#### 제외 마스크 만들기

```txt
normal = np.ones(len(office), dtype=bool)normal[special] = Falseprint("특이매물", special)print("정상매물", normal.sum())
```

```txt
특이매물 [53 13  2 92 71]
정상매물 195
```

처음에는 모든 행을 `True`로 만든 뒤 특이매물 위치만 `False`로 바꿨다. 원문의 `정상매물`은 실습에서 의도적으로 추가한 5건을 제외한 행을 뜻한다.

#### 같은 모델로 평가 대상 비교하기

```txt
all_rows = np.ones(len(office), dtype=bool)cases = [    ("전체 200건", all_rows),    ("특이매물 제외 195건", normal)]for name, mask in cases:    y_true = y[mask]    y_hat = y_pred[mask]    mae = mean_absolute_error(y_true, y_hat)    rmse = root_mean_squared_error(y_true, y_hat)    r2 = r2_score(y_true, y_hat)    print(f"{name} MAE {mae} | RMSE {rmse} | RScore {r2}")
```

저장된 결과를 소수점 둘째 자리 중심으로 정리했다.

| 평가 대상 | MAE | RMSE | R² |
| --- | --- | --- | --- |
| 전체 200건 | 2492.50 | 4030.01 | 0.8034 |
| 특이매물 제외 195건 | 2075.10 | 2731.54 | 0.9024 |

두 경우 모두 **전체 200건으로 학습한 동일한 모델**을 사용했다. 특이매물을 제외한 195건으로 모델을 다시 학습한 과정은 없다.

평가에서 큰 오차를 가진 행이 제외되면서 MAE와 RMSE가 줄었다. 평가 대상이 달라졌기 때문에 이 결과만으로 모델 자체가 개선됐다고 판단할 수는 없다.

### 7. 오류 확인과 회고

#### DataFrame 컬럼 선택

```txt
X = office[["area"]]y = office["price"]
```

`office(["area"])`나 `office(price)`처럼 괄호를 사용하면 DataFrame을 함수처럼 호출해 오류가 난다. 컬럼 선택에는 대괄호를 사용하고, 모델 입력 `X`는 이중 대괄호로 2차원을 유지한다.

## 03. 검증 및 트러블슈팅

특이매물 제외 전후 평가는 같은 학습 모델의 평가 집합을 바꾼 결과다. 모델을 다시 학습해 성능이 좋아졌다고 말할 수 없다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 선 그래프와 산점도가 어떤 정보를 보여 주는지 비교한다.
- [ ] DataFrame에서 X를 2차원, y를 1차원으로 선택한다.
- [ ] MAE·RMSE·R²를 비교하고 동일 평가 집합의 비교가 중요한 이유를 설명한다.
