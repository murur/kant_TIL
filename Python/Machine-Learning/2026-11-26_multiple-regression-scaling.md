# 2026-11-26 TIL | 다중선형회귀·스케일링·SGD

## 01. 학습 개요

- **학습일:** 2026-11-26
- **분류:** Python/Machine-Learning
- **핵심 키워드:** 다중회귀, train_test_split, StandardScaler, SGDRegressor, faces
- **한 줄 요약:** 여러 입력으로 회귀 모델을 학습하고 학습·테스트 분리, 스케일링, SGD, 얼굴 이미지 데이터 탐색을 실습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1 다중 선형회귀 학습과 예측

이 부분은 03\_ml.ipynb에서 어제의 다중 입력 산점도와 히트맵 다음에 추가됐다. 재실습할 때는 원본의 기존 라이브러리 import와 다중회귀용 10행 df 생성 셀을 먼저 실행한다. 이 df의 컬럼은 study\_hours, sleep\_hours, practice\_count, score다. 단순회귀 실습의 hours와 scores가 있는 df와 구분한다.

#### 입력과 정답 분리

```txt
# 복수개의 입력데이터
features = ["study_hours", "sleep_hours", "practice_count"]

# 입력데이터 (2차원)
X = df[features]
# 정답데이터 (1차원)
y = df["score"]

# 데이터 차원 확인
print(X.shape)
print(y.shape)
```

**노트북에 저장된 실행 결과**

```txt
(10, 3)
(10,)
```

X는 학생 10명의 입력 3개를 담은 2차원 DataFrame이고 y는 점수 10개를 담은 1차원 Series다. features 목록의 순서가 이후 model.coef\_와 연결된다.

#### 모델 학습

```txt
# 다중 선형회귀 모델 객체 생성
model = LinearRegression()

# 입력 데이터 3, 출력 데이터 1 사용해서 학습
model.fit(X, y)
```

**노트북에 저장된 실행 결과**

```txt
LinearRegression()
```

한 학생의 점수를 공부시간, 수면시간, 문제풀이 개수의 조합으로 예측하도록 학습했다.

#### 가중치와 절편

```txt
print("가중치", model.coef_)
print("절편", model.intercept_)
```

**노트북에 저장된 실행 결과**

```txt
가중치 [5.80222725 2.68100001 0.63219852]
절편 17.660208080206644
```

| 입력 | 계수 |
| --- | --- |
| study\_hours | 5.80222725 |
| sleep\_hours | 2.68100001 |
| practice\_count | 0.63219852 |
| 절편 | 17.66020808 |

예측 식은 다음과 같다.

예측점수 = 5.80222725 × 공부시간 + 2.68100001 × 수면시간 + 0.63219852 × 문제풀이 개수 + 17.66020808

각 계수는 다른 입력을 고정한 상태에서 해당 입력이 1단위 달라질 때의 모델 예측 변화량이다. 시간과 문제 개수는 단위가 달라 계수 크기만으로 중요도를 단정할 수 없다. 이 작은 데이터로 학습한 관계를 인과관계로 해석하지 않는다.

#### 계수 막대그래프

```txt
# 입력변수(독립변수, Feature)와 가중치(기울기, Weight) DataFrame으로 생성
coef_df = pd.DataFrame({
    "feature": features,
    "weight": model.coef_
})

# coef_df

plt.figure(figsize=(6, 2))

# 가로바 막대 그래프
plt.barh(
    coef_df["feature"], # 세로축에 표시
    coef_df["weight"],
    color="blue"
)
plt.show()
```

가로 막대 길이로 세 계수를 비교한다. 공부시간 막대가 가장 길지만 원래 단위가 다른 입력이라는 점을 함께 읽는다.

#### 새 학생의 점수 예측

```txt
# 새로운 데이터 생성
new_data = pd.DataFrame({
    "study_hours": [4],
    "sleep_hours": [7],
    "practice_count": [30]
})

# 학습한 모델로 시험 성적 예측
prediction = model.predict(new_data)

# 예측 결과
print(f"예측 성적: {prediction[0]:.2f}점")
```

**노트북에 저장된 실행 결과**

```txt
예측 성적: 78.60점
```

공부 4시간, 수면 7시간, 문제풀이 30개를 입력했을 때 78.60점이 예측됐다. 학습 때 사용한 컬럼명과 순서에 맞춰 새 DataFrame을 만든다.

#### 회귀식을 직접 계산

```txt
# 5.80222725 2.68100001 0.63219852
# 17.66

# (4 * 5.80222725) + (7 * 2.68100001) + (30 * 0.63219852) + 17.66

x1 = 4
x2 = 7
x3 = 30

# 학습된 가중치(기울기)
w1, w2, w3 = model.coef_
# 학습된 절편(편향, bias)
b = model.intercept_

# 회귀공식에 대입
result = w1 * x1 + w2 * x2 + w3 * x3 + b

print(f"직접 계산: {result:.4f}")
print(f"predict 계산: {prediction[0]:.4f}")
```

**노트북에 저장된 실행 결과**

```txt
직접 계산: 78.6021
predict 계산: 78.6021
```

학습된 계수와 절편을 공식에 대입한 값과 predict의 결과가 소수점 네 자리까지 일치했다. 직접 계산하면 예측이 어떤 식으로 만들어졌는지 확인할 수 있다.

### 2 잔차와 학습 성능 확인

```txt
# 전체 학습 데이터에 대한 예측값
y_pred = model.predict(X)

# 실제값과 예측값을 비교하기 위해 복사본 생성
result_df = df.copy()

# 없는 열을 명시면 자동으로 추가된다.
result_df["예측값"] = y_pred
# 오차 계산 새로운 열로 추가
result_df["예측오차"] = y - y_pred

result_df.round(2)
```

**노트북에 저장된 실행 결과**

```txt
study_hours  sleep_hours  practice_count  score    예측값  예측오차
0            1            6              10     47  45.87  1.13
1            2            8              15     58  60.20 -2.20
2            3            5              20     60  61.12 -1.12
3            4            7              25     76  75.44  0.56
4            5            8              30     87  87.09 -0.09
5            2            5              12     49  50.26 -1.26
6            3            8              28     73  74.22 -1.22
7            5            6              22     77  76.67  0.33
8            4            6              32     79  77.19  1.81
9            1            8               8     52  49.97  2.03
```

df.copy()로 비교용 표를 만들고 예측값과 잔차를 추가했다. 이 코드의 예측오차는 실제값 − 예측값이다. 양수면 모델이 낮게 예측했고 음수면 높게 예측했다. round(2)는 반환되는 표의 값을 반올림하며 원래 y\_pred를 바꾸지는 않는다.

```txt
# 오차 절대 평균 (MAE)
mae = mean_absolute_error(y, y_pred)
# 오차 제곱 평균 (MSE)
mse = mean_squared_error(y, y_pred)
# R2 score 결정계수
r2 = r2_score(y, y_pred)

print(f"MAE: {mae:.4f}")
print(f"MSE: {mse:.4f}")
print(f"R2 : {r2:.4f}")
```

**노트북에 저장된 실행 결과**

```txt
MAE: 1.1739
MSE: 1.8252
R2 : 0.9900
```

10행 전체로 학습한 모델을 같은 10행으로 평가했다. MAE는 약 1.17점이고 MSE는 약 1.83점²다. R²는 0.9900이지만 이것을 새 학생에 대한 정확도 99%로 읽지 않는다.

### 3 학습 데이터와 테스트 데이터 분리

```txt
# 학습 데이터와 테스트 데이터 분리
# X_train, X_test, y_train, y_test
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.3,
    random_state=42
)

print("X_train", X_train.shape)
print("X_test", X_test.shape)
print("y_train", y_train.shape)
print("y_test", y_test.shape)
```

**노트북에 저장된 실행 결과**

```txt
X_train (7, 3)
X_test (3, 3)
y_train (7,)
y_test (3,)
```

test\_size=0.3으로 10명 중 7명은 학습용, 3명은 테스트용으로 나눴다. X와 y를 한 번에 분리해 같은 학생의 입력과 정답이 함께 이동한다. random\_state=42는 분리 결과의 재현성을 위한 설정이다.

```txt
test_model = LinearRegression()
# 70% 데이터로 학습
test_model.fit(X_train, y_train)
# 학습하지 않은 데이터로 결과 예측
test_pred = test_model.predict(X_test)

print(f"MAE: {mean_absolute_error(y_test, test_pred):.4f}")
print(f"MSE: {mean_squared_error(y_test, test_pred):.4f}")
print(f"R2: {r2_score(y_test, test_pred):.4f}")
```

**노트북에 저장된 실행 결과**

```txt
MAE: 3.0870
MSE: 10.6380
R2: 0.9327
```

새 test\_model을 학습용 7행으로만 학습한 뒤 학습하지 않은 3행을 예측했다. 전체 데이터 학습 점수와 비교하면 테스트 MAE는 약 3.09점으로 더 크다. 두 결과는 평가 대상과 학습 데이터가 달라 수치만으로 모델의 우열을 결론 내릴 수 없다. 테스트가 3명이라 분리 방식에 따른 변동도 클 수 있다.

### 4 StandardScaler와 SGD

#### 원래 입력 크기 확인

```txt
# describe() : 기초적인 통계 수치 확인
X.describe().round(2)
```

**노트북에 저장된 실행 결과**

```txt
study_hours  sleep_hours  practice_count
count        10.00        10.00           10.00
mean          3.00         6.70           20.20
std           1.49         1.25            8.63
min           1.00         5.00            8.00
25%           2.00         6.00           12.75
50%           3.00         6.50           21.00
75%           4.00         8.00           27.25
max           5.00         8.00           32.00
```

공부시간 범위는 1\~5, 수면시간은 5\~8, 문제풀이 개수는 8\~32다. 입력마다 단위와 크기가 다르므로 SGD가 계수를 갱신할 때 비슷한 척도로 처리할 수 있도록 표준화를 적용했다. 이 describe는 전체 입력의 탐색 통계이며 이후 scaler 학습은 X\_train만 사용한다.

#### 학습 데이터로 표준화 기준 만들기

```txt
from sklearn.preprocessing import StandardScaler

# 표준화 객체 생성
scaler = StandardScaler()

# 학습 데이터에 대해 평균, 표준편차를 계산하고 데이터를 표준화(-1 ~ 0 ~ +1)
X_train_scaled = scaler.fit_transform(X_train)

X_test_scaled = scaler.transform(X_test)

scaled_df = pd.DataFrame(
    X_train_scaled,
    columns=features
)

scaled_df.round(2)
```

**노트북에 저장된 실행 결과**

```txt
study_hours  sleep_hours  practice_count
0        -1.38        -0.76           -1.32
1         1.20        -0.76            0.20
2        -0.09        -1.65           -0.05
3        -1.38         1.02           -1.58
4         1.20         1.02            1.21
5         0.55         0.13            0.58
6        -0.09         1.02            0.96
```

StandardScaler의 변환은 z = (x − 학습 평균) / 학습 표준편차다. fit\_transform(X\_train)은 학습용 통계량을 계산하고 변환까지 수행한다. 테스트 데이터는 transform만 호출해 같은 학습 기준으로 변환한다. 테스트 데이터를 포함해 평균과 표준편차를 학습하면 평가 데이터 정보가 전처리에 들어간다.

원문 주석의 표준화(-1 \~ 0 \~ +1)는 고정 범위라는 뜻으로 해석하면 안 된다. 출력에도 -1.65, 1.21처럼 범위를 벗어난 값이 있다. 평균을 0, 분산을 1로 맞추는 과정이며 StandardScaler는 표준편차 계산에 ddof=0을 쓴다. 변환 후 표에 붙은 0\~6 인덱스는 새 DataFrame의 인덱스다.

#### 표준화한 데이터로 SGD 학습

```txt
from sklearn.linear_model import SGDRegressor

sgd = SGDRegressor(
    loss="squared_error",       # MSE 손실함수
    learning_rate="constant",   # 일정하게 학습
    eta0=0.01,                  # 초기 학습률
    max_iter=3000,              # 최대 Epoch 횟수
    random_state=42             # 난수 발생 seed
)

# 표준화된 학습 데이터(70%)로 모델 학습
sgd.fit(X_train_scaled, y_train)

# 표준화된 검증 데이터(30%)로 모델 예측
sgd_pred = sgd.predict(X_test_scaled)

# 모델 평가
print(f"MAE: {mean_absolute_error(y_test, sgd_pred):.4f}")
print(f"MSE: {mean_squared_error(y_test, sgd_pred):.4f}")
print(f"R2: {r2_score(y_test, sgd_pred):.4f}")
```

**노트북에 저장된 실행 결과**

```txt
MAE: 2.8169
MSE: 8.5966
R2: 0.9456
```

표준화된 학습용 7행으로 SGD를 학습하고 표준화된 테스트용 3행을 예측한다. max\_iter=3000은 fit의 최대 epoch 수이며 중단 조건에 따라 실제 반복은 더 적을 수 있다. learning\_rate="constant"와 eta0=0.01로 일정한 학습률을 사용한다. 기본 l2 정규화도 적용된다.

| 평가 | MAE | MSE | R² |
| --- | --- | --- | --- |
| 전체 10행 학습 후 같은 10행 평가 | 1.1739 | 1.8252 | 0.9900 |
| LinearRegression 학습 7행 테스트 3행 | 3.0870 | 10.6380 | 0.9327 |
| 표준화 후 SGD 학습 7행 테스트 3행 | 2.8169 | 8.5966 | 0.9456 |

이번 테스트 3행에서는 SGD의 오차가 조금 작다. 알고리즘과 전처리·정규화 설정이 함께 다르므로 표준화만의 효과를 분리해 입증한 실험은 아니다.

### 5 학습 과정 기록과 시각화

```txt
sgd = SGDRegressor(
    loss="squared_error",       # MSE 손실함수
    learning_rate="constant",   # 일정하게 학습
    eta0=0.01,                  # 초기 학습률
    random_state=42             # 난수 발생 seed
)

history = []

# 500 Epoch 학습
for epoch in range(500):
    # 1 Epoch 한번 학습
    sgd.partial_fit(X_train_scaled, y_train)
    pred = sgd.predict(X_train_scaled)

    history.append({
        "epoch": epoch + 1,
        "w1": sgd.coef_[0],
        "w2": sgd.coef_[1],
        "w3": sgd.coef_[2],
        "bias": sgd.intercept_[0],
        "mse": mean_squared_error(y_train, pred)
    })

history_df = pd.DataFrame(history)
history_df.tail()
```

**노트북에 저장된 실행 결과**

```txt
epoch        w1        w2        w3       bias       mse
495    496  9.924025  3.620886  3.290704  67.424572  0.144615
496    497  9.924418  3.620984  3.290298  67.424569  0.144605
497    498  9.924807  3.621080  3.289895  67.424567  0.144594
498    499  9.925193  3.621176  3.289496  67.424564  0.144584
499    500  9.925575  3.621271  3.289101  67.424562  0.144573
```

여기서 sgd를 다시 생성하므로 앞의 fit 결과에서 이어지는 학습이 아니다. 새 모델에 partial\_fit을 500회 호출하며 한 번에 학습 데이터 한 epoch를 처리한다. w1·w2·w3·bias와 학습 MSE를 기록했다.

500 epoch에서 w1≈9.925575, w2≈3.621271, w3≈3.289101, bias≈67.424562이고 학습 MSE는 약 0.144573이다. 앞 절의 테스트 MSE 8.5966과는 모델도 평가 데이터도 다르다. 표준화한 입력의 계수이므로 원래 단위로 학습한 5.80·2.68·0.63과 직접 비교하지 않는다. 이 최종 500 epoch 모델의 테스트 결과는 원본에 저장돼 있지 않다.

#### 손실과 첫 계수 변화

```txt
# 손실곡선
# X = epoch
# Y = mse
# plot

plt.plot(
    history_df["epoch"],
    history_df["mse"]
)
plt.show()

# w1 가중치 차트
# X = epoch

plt.plot(
    history_df["epoch"],
    history_df["w1"]
)
plt.show()
```

첫 그래프는 epoch에 따른 학습 MSE, 두 번째는 공부시간의 표준화 계수 w1의 변화다. 학습 손실이 줄어드는지 살펴본다. 두 그래프의 가로축은 모두 epoch다.

#### 세 계수 함께 보기

```txt
fig, axe = plt.subplots(figsize=(10, 5))

axe.plot(
    history_df["epoch"],
    history_df["w1"],
    label="study"
)
axe.plot(
    history_df["epoch"],
    history_df["w2"],
    label="sleep"
)
axe.plot(
    history_df["epoch"],
    history_df["w3"],
    label="count"
)
plt.legend()
plt.grid(alpha=0.3)
plt.show()
```

study는 w1, sleep은 w2, count는 w3에 대응한다. 같은 반복 구간에서 각 계수가 어떻게 달라지는지 비교한다. 모델을 초기화하지 않고 학습 셀만 재실행하면 다른 학습 이력이 생길 수 있으므로 실행 순서도 확인한다.

### 6 얼굴 데이터와 픽셀 탐색

04\_knn.ipynb의 오늘 범위는 얼굴 데이터 준비와 시각화다. 다음 KNN 분류 실습을 위해 사진이 숫자 배열로 어떻게 표현되는지 확인했다. 현재 파일의 마지막은 인물별 사진 출력이며 KNeighborsClassifier 학습이나 분류 정확도 결과는 아직 포함돼 있지 않다.

#### 얼굴 데이터 불러오기

```txt
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import fetch_olivetti_faces

# 얼굴 데이터 다운로드
faces = fetch_olivetti_faces(data_home="./datasets")
```

fetch\_olivetti\_faces로 Olivetti 얼굴 데이터를 불러온다. data\_home="./datasets"는 다운로드와 캐시 위치다. 데이터가 없으면 최초 다운로드에 인터넷 연결이 필요하다.

#### 이미지와 정답의 크기

```txt
print("사진 묶음 크기:", faces.images.shape)
print("정답 묶음 크기:", faces.target.shape)
# np.unique()
print("사람 종류:", np.unique(faces.target))
```

**노트북에 저장된 실행 결과**

```txt
사진 묶음 크기: (400, 64, 64)
정답 묶음 크기: (400,)
사람 종류: [ 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39]
```

| 항목 | 의미 |
| --- | --- |
| images.shape의 400 | 전체 사진 수 |
| images.shape의 64 × 64 | 사진 한 장의 세로·가로 픽셀 수 |
| target.shape의 400 | 각 사진에 대응하는 사람 번호 수 |
| target의 0\~39 | 사람 40명의 구분 라벨 |

사람마다 사진이 10장씩 있다. target은 실제 이름이 아닌 데이터셋 내부 라벨이다. np.unique는 중복 없는 라벨을 보여준다.

#### 첫 번째 얼굴 표시

```txt
plt.figure(figsize=(3,3))

# 0번째 사진 출력
plt.imshow(faces.images[0], cmap="grey", vmin=0, vmax=1)
plt.title(f"Person {faces.target[0]}")
plt.axis("off")
plt.show()
```

faces.images\[0\]은 첫 사진이고 target\[0\]은 그 사진의 사람 번호다. cmap="grey"는 회색조, vmin=0과 vmax=1은 밝기 표시 범위를 지정한다. axis("off")로 축을 숨겼다.

#### 일부 픽셀 잘라보기

```txt
corner = faces.images[0][20:28, 20:28]

print("가장 어두운 값:", faces.images.min())
print("가장 밝은 값:", faces.images.max())
```

**노트북에 저장된 실행 결과**

```txt
가장 어두운 값: 0.0
가장 밝은 값: 1.0
```

20:28은 20\~27번 위치를 선택하므로 corner는 8 × 8 배열이다. 변수명은 corner지만 사진의 실제 맨 모서리인 \[0:8, 0:8\]을 자른 것은 아니다. min과 max 출력은 잘라낸 부분이 아니라 전체 faces.images에 대해 계산했다. 이 데이터는 0이 가장 어둡고 1이 가장 밝다.

#### 픽셀 값 표시

```txt
fig, ax = plt.subplots(figsize=(5,5))
ax.imshow(corner, cmap="grey", vmin=0, vmax=1)
for r in range(8):
    for c in range(8):
        # r번째 행, c번째 열
        v = corner[r,c]
        ax.text(c,r, f"{v:.1f}")
plt.show()
```

corner\[r, c\]는 r행 c열의 밝기다. ax.text(c, r, ...)는 가로 좌표에 열 c, 세로 좌표에 행 r을 넣어 같은 위치에 숫자를 표시한다. .1f는 소수점 한 자리 출력이다. 서로 다른 픽셀도 반올림하면 같은 숫자로 보일 수 있다. 이중 반복문으로 64개 셀을 순회한다.

### 7 인물별 이미지 출력

```txt
def show_persion(person):
    pics = faces.images[faces.target == person]

    fig, axes = plt.subplots(1, 10, figsize=(15, 2))
    for ax, img in zip(axes, pics):
        ax.imshow(img, cmap="grey", vmin=0, vmax=1)
        ax.axis("off")

    plt.show()

show_persion(0)
show_persion(7)
```

faces.target == person이 같은 사람 번호에 해당하는 사진을 선택한다. subplots(1, 10)은 한 줄에 10개의 표시 영역을 만든다. zip(axes, pics)는 각 영역과 사진을 묶고 imshow로 하나씩 그린다. 0번과 7번 사람의 사진 10장씩을 확인했다.

## 03. 검증 및 트러블슈팅

스케일러는 학습 데이터로 fit하고 테스트에는 transform을 적용하는 방식으로 데이터 누수를 방지한다. 얼굴 이미지 실습은 데이터 탐색이며 분류 성능 측정으로 보지 않는다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 입력 컬럼 수와 회귀 계수 수의 관계를 확인한다.
- [ ] train/test 분리 이후 스케일러 fit/transform 순서를 설명한다.
- [ ] 같은 데이터 조건에서 선형회귀와 SGD 평가를 비교하고 얼굴 배열의 shape을 확인한다.
