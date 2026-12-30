# 2026-11-25 TIL | 선형회귀·회귀 평가와 SGD 학습

## 01. 학습 개요

- **학습일:** 2026-11-25
- **분류:** Python/Machine-Learning
- **핵심 키워드:** LinearRegression, coef_, intercept_, predict, SGDRegressor, learning curve
- **한 줄 요약:** 학생 성적 예측을 통해 선형회귀 계수·절편·평가 지표 및 SGD 학습을 시각화했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 성적 데이터 준비

```txt
import pandas as pd
import matplotlib.pyplot as plt

# 선형회귀 모델 임포트
from sklearn.linear_model import LinearRegression

# 한글 폰트 설정
# plt.rcParams["font.family"] = "Malgun Gothic"   # 윈도우 사용자
plt.rcParams["font.family"] = "AppleGothic"     # 맥 사용자

# 데이터 (딕셔너리)
data = {
    "hours": [1, 2, 3, 4, 5],
    "scores": [47, 53, 65, 73, 87]
}

# 판다스 데이터프레임으로 전환
df = pd.DataFrame(data)
df
```

공부시간 1\~5시간과 시험점수 5개를 표로 만들었다. AppleGothic은 맥 한글 폰트 설정이다. 이후 셀에서 df를 다른 표로 재할당하므로 위에서부터 순서대로 실행한다.

#### 저장된 실행 결과

```txt
hours  scores
0      1      47
1      2      53
2      3      65
3      4      73
4      5      87
```

### 입력과 정답 분리

```txt
# 입력 데이터 (피쳐:Feature) : 2차원 - 독립변수
X = df[["hours"]]   # 공부시간

# 출력 데이터 (Target) : 1차원 - 정답 : 종속변수
y = df["scores"]    # 시험점수
```

X는 입력 특성으로 shape (5, 1)의 2차원 DataFrame이다. y는 shape (5,)의 Series다. 이 단계는 입력과 정답을 나누는 작업이며 학습용과 테스트용 데이터 분리는 아직 수행하지 않았다.

### 선형회귀 모델 학습

```txt
# 선형회귀 모델 객체 생성
model = LinearRegression()
# 모델 학습
model.fit(X, y)
```

fit은 X와 y의 관계를 학습한다. 현재 기본 LinearRegression은 최소제곱 선형회귀 모델이다. 이 호출 자체가 아래 SGD 반복문을 실행하는 것은 아니다.

#### 저장된 실행 결과

```txt
LinearRegression()
```

### 기울기와 절편 확인

```txt
# 다중 선형회귀의 경우 결과값이 배열로 리턴
# 기울기는 배열 리턴
print(f"기울기: {model.coef_[0]:.2f}")  # 기울기 Weight
print(f"절편: {model.intercept_:.2f}")  # 절편 Bias
```

학습 식은 예측점수 = 10 × 공부시간 + 35다. 단일 특성일 때도 coef\_는 배열이므로 \[0\]으로 첫 계수를 읽는다. intercept\_는 이 예제에서 스칼라다.

#### 저장된 실행 결과

```txt
기울기: 10.00
절편: 35.00
```

### 6시간 공부한 경우 예측

```txt
# 6시간 학습한 학생의 성적 예측
new_data = pd.DataFrame({"hours": [6]}) # X 독립변수 1개 추가

predicted_score = model.predict(new_data)
print(f"6시간 학습한 학생의 예상 성적: {predicted_score[0]:.2f}점")
```

10 × 6 + 35 = 95점이다. 원본 경사하강법 설명 메모의 96점은 코드 결과와 맞지 않는다. 학습 범위 1\~5시간 밖인 6시간 예측은 외삽이다. 실습의 선형 관계가 실제 성적에서도 계속 유지된다고 단정할 수 없다.

#### 저장된 실행 결과

```txt
6시간 학습한 학생의 예상 성적: 95.00점
```

### 회귀 결과 시각화

```txt
# 학습 데이터에 대한 예측값
y_pred = model.predict(X)
print("학습 데이터에 대한 예측값:", y_pred)

plt.figure(figsize=(6, 3))

# 실제 성적 (산점도)
plt.scatter(X["hours"], y, color="blue", label="실제 성적")

# 예측한 성적 (회귀직선)
plt.plot(X["hours"], y_pred, color="red", label="예측 성적")

# 6시간 학습한 학생의 예측 성적
plt.scatter(6, predicted_score[0], color="green", label="6시간 예측 성적")

plt.title("공부시간 대비 성적 예측")
plt.xlabel("공부 시간")
plt.ylabel("성적")
plt.legend()
plt.show()
```

파란 점은 실제 성적, 빨간 선은 학습 입력에 대한 예측, 초록 점은 6시간의 예측이다. 원본에 저장된 그래프는 노트북 링크에서 볼 수 있다. Markdown에는 그래프 코드와 해설을 담았다.

#### 저장된 실행 결과

```txt
학습 데이터에 대한 예측값: [45. 55. 65. 75. 85.]
```

### 학습 데이터 평가

```txt
from sklearn.metrics import mean_absolute_error
from sklearn.metrics import mean_squared_error
from sklearn.metrics import r2_score

# MAE : 오차 절대 평균
# 오차의 크기를 직관적으로 이해
mae = mean_absolute_error(y, y_pred)
print(f"학습데이터에 대한 평균 절대 오차(MAE): {mae:.2f}")

# MSE : 오차 제곱 평균
# 제곱하는 이유는 큰 오차에 대해서 민감하게 반응
mse = mean_squared_error(y, y_pred)
print(f"학습데이터에 대한 평균 제곱 오차(MSE): {mse:.2f}")

# R2 Score : 결정계수
# 모델이 실제 데이터를 얼마만큼 정확한지를 나타내는 지표
# 0 <==> 1
# 음수일 경우 학습 실패
r2 = r2_score(y, y_pred)
print(f"학습데이터에 대한 결정 계수(R^2): {r2:.2f}")
```

실제 \[47, 53, 65, 73, 87\]과 예측 \[45, 55, 65, 75, 85\]의 오차 절댓값 합은 8이므로 MAE는 1.6이다. 제곱오차 합은 16이므로 MSE는 3.2다. R²의 반올림 전 값은 약 0.9843이다. 원문 주석의 0\~1 및 음수면 학습 실패는 보완이 필요하다. R²는 음수도 가능하며 그 평가 집합에서 평균값 예측보다 성능이 낮다는 뜻이다. 0.98을 정확도 98%로 해석하지 않는다. 모두 학습 데이터 기준 점수다.

#### 저장된 실행 결과

```txt
학습데이터에 대한 평균 절대 오차(MAE): 1.60
학습데이터에 대한 평균 제곱 오차(MSE): 3.20
학습데이터에 대한 결정 계수(R^2): 0.98
```

### 경사하강법 데이터 준비

```txt
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.linear_model import LinearRegression
# 배치 경사하강법 (BGD) : 전체 데이터를 사용, 시간, 리소스 많이 사용
# 확률적 경사하강법 (SGD) : 확률적을 1개의 데이터를 추출해서 하강 방법
from sklearn.linear_model import SGDRegressor
from sklearn.metrics import mean_squared_error

# 학습 데이터 생성
df = pd.DataFrame({
    "hours": [1, 2, 3, 4, 5],
    "scores": [47, 53, 65, 73, 87]
})

# 독립변수 (입력변수 : Feature)
X = df[["hours"]]
# 종속변수 (정답 : Target)
y = df["scores"]

df
```

경사하강법은 손실을 줄이는 방향으로 계수를 조금씩 갱신하는 최적화 방법이다. 배치 방식은 전체 데이터의 기울기를 사용하고 SGD는 샘플별 갱신을 수행한다. 이번에는 같은 성적 데이터로 계산 과정을 비교한다.

#### 저장된 실행 결과

```txt
hours  scores
0      1      47
1      2      53
2      3      65
3      4      73
4      5      87
```

### 비교 기준 모델 확인

```txt
# 선형회귀
model = LinearRegression()
# 모델 학습
model.fit(X, y)
# 예측값
y_pred = model.predict(X)
# 결과값 : 경사하강법으로 도달하려는 목표
print(f"Weight: {model.coef_[0]:.2f}")
print(f"Bias: {model.intercept_:.2f}")
print(f"MSE: {mean_squared_error(y, y_pred):.4f}")
```

최소제곱 모델의 w=10, b=35, MSE=3.2를 비교 기준으로 삼는다. 같은 데이터에 대해 SGD가 어느 정도 가까워지는지 살펴본다.

#### 저장된 실행 결과

```txt
Weight: 10.00
Bias: 35.00
MSE: 3.2000
```

### SGDRegressor 설정

```txt
sgd = SGDRegressor(
    loss="squared_error",       # 제곱 오차 기반 손실함수
    learning_rate="constant",   # 학습률을 일정하게 유지
    eta0=0.01,                  # 초기 학습률
    max_iter=1000,              # 학습횟수 fit() 반복 회수
    shuffle=False,              # 학습 데이터 섞지 않음
    random_state=42             # 난수 시드 설정
)
```

squared\_error는 제곱오차 손실, constant와 eta0=0.01은 일정한 학습률, shuffle=False는 데이터 순서를 섞지 않는 설정이다. random\_state는 난수 설정이다. max\_iter는 fit에서의 최대 epoch 수이며 partial\_fit 호출 한 번을 1000회 반복시키는 옵션은 아니다. 원문 주석의 fit 반복 횟수는 fit 호출 횟수로 읽으면 안 된다. penalty의 기본값은 l2, alpha는 0.0001이므로 최소제곱 기준과 학습 목적에도 작은 차이가 있다.

### partial\_fit으로 학습 기록

```txt
# 전체 데이터를 기준으로 총 몇회 반복
epochs = 1000

# 학습과정 저장 리스트
history = []

for epoch in range(epochs):
    # 전체 데이터 1회 학습 (1 epoch)
    sgd.partial_fit(X, y)

    # 1회 학습 후 예측
    y_pred = sgd.predict(X)

    # 현재 모델의 MSE 계산
    mse = mean_squared_error(y, y_pred)

    # 현재 학습 결과 저장(누적)
    history.append({
        "epoch": epoch + 1,
        "weight": sgd.coef_[0],
        "bias": sgd.intercept_[0],
        "mse": mse
    })

# 학습 기록 => DataFrame 으로 변환
history_df = pd.DataFrame(history)
history_df
```

partial\_fit 한 번은 전달한 데이터를 한 epoch 학습한다. 여기서는 1000번 호출하므로 1000 epoch를 진행한다. 각 epoch 뒤 학습 데이터에서 예측해 MSE를 기록한다. weight와 bias도 함께 저장해 history\_df를 만들었다. 모델 생성 셀 없이 반복문만 다시 실행하면 기존 모델에서 추가 학습되므로 새 실험에서는 sgd를 다시 만든다.

#### 저장된 실행 결과

```txt
epoch     weight       bias          mse
0        1   8.455225   2.731163  1369.816039
1        2  12.813586   4.270770   515.808449
2        3  15.045308   5.190714   269.417813
3        4  16.173242   5.787904   193.744630
4        5  16.728403   6.216494   167.673523
..     ...        ...        ...          ...
995    996  10.129378  34.741070     3.250171
996    997  10.129367  34.741113     3.250168
997    998  10.129357  34.741155     3.250165
998    999  10.129346  34.741197     3.250162
999   1000  10.129335  34.741238     3.250159

[1000 rows x 4 columns]
```

### 특정 epoch의 결과 선택

```txt
history_df[ history_df["epoch"].isin([1,5,10,50,100,300,500,1000]) ]
```

isin으로 지정한 epoch만 선택했다. 첫 MSE 1369.816039가 1000 epoch에서 3.250159로 줄었다. 기울기는 초기에 17 근처까지 증가했다가 10 근처로 내려오고 절편은 35에 가까워진다. 모든 계수가 매번 단조롭게 움직이는 것은 아니다.

#### 저장된 실행 결과

```txt
epoch     weight       bias          mse
0        1   8.455225   2.731163  1369.816039
4        5  16.728403   6.216494   167.673523
9       10  17.060518   7.615610   141.377004
49      50  15.031795  15.629821    72.111791
99     100  13.294764  22.401342    32.278720
299    300  10.678818  32.599172     4.254356
499    500  10.223895  34.372614     3.302220
999   1000  10.129335  34.741238     3.250159
```

### 학습 손실 그래프

```txt
plt.figure(figsize=(10,5))

# Epoch에 따른 MSE 변화
plt.plot(
    history_df["epoch"],
    history_df["mse"],
    color="blue",
    label="학습 손실(Training Loss)"
)
plt.xlabel("Epoch")
plt.ylabel("MSE")
plt.grid(alpha=0.3)
plt.legend()
plt.show()
```

x 데이터는 epoch, y 데이터는 MSE다. 원문 plt.xlabel("Loss")는 x축 의미와 달라 아래에는 Epoch로 수정했다. Traing Loss는 Training Loss로 고쳤으며 범례 표시도 추가했다. 학습 손실이 낮아지는 것은 확인할 수 있지만 새 데이터 성능은 별도 평가가 필요하다.

### 기울기와 절편 그래프

```txt
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 기울기 변화
axes[0].plot(
    history_df["epoch"],
    history_df["weight"],
    color="blue"
)
axes[0].grid(alpha=0.3)
axes[0].set_ylabel("Weight")

# 절편 변화
axes[1].plot(
    history_df["epoch"],
    history_df["bias"],
    color="blue"
)
axes[1].grid(alpha=0.3)
axes[1].set_ylabel("Bias")

plt.show()
```

왼쪽 그래프는 기울기, 오른쪽은 절편의 변화다. 두 그래프의 가로축은 epoch다. 최소제곱 해 10과 35 쪽으로 접근하는 흐름을 본다.

### SGD 최종 예측

```txt
# 최종 학습된 기울기, 절편
print(f"기울기(w): {sgd.coef_[0]:.2f}")
print(f"절편(b): {sgd.intercept_[0]:.2f}")

# 6시간 학습한 학생
new_data = pd.DataFrame({"hours": [6]})

# 경사하강법으로 학습한 모델로 예측
prediction = sgd.predict(new_data)

print(f"예측 성적: {prediction[0]:.2f}점")
```

1000 epoch 뒤 기울기는 약 10.129335, 절편은 약 34.741238이다. 6시간 예측은 95.52점으로 최소제곱 결과 95.00점과 가깝다. 일정한 학습률, 샘플별 갱신, 정규화 등 설정이 있으므로 수치가 완전히 같아질 필요는 없다.

#### 저장된 실행 결과

```txt
기울기(w): 10.13
절편(b): 34.74
예측 성적: 95.52점
```

### 다중회귀용 데이터 준비

```txt
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error
from sklearn.metrics import mean_squared_error
from sklearn.metrics import r2_score

# 데이터 생성
df = pd.DataFrame({
    "study_hours":    [1, 2, 3, 4, 5, 2, 3, 5, 4, 1],
    "sleep_hours":    [6, 8, 5, 7, 8, 5, 8, 6, 6, 8],
    "practice_count": [10, 15, 20, 25, 30, 12, 28, 22, 32, 8],
    "score":          [47, 58, 60, 76, 87, 49, 73, 77, 79, 52]
})

df
```

공부시간, 수면시간, 문제풀이 개수 세 입력과 점수로 구성된 10행 데이터다. 다중 선형회귀의 식은 점수 = w1 × 공부시간 + w2 × 수면시간 + w3 × 문제풀이 개수 + b 형태다. 원본은 데이터와 상관관계 탐색까지 포함하며 이 세 특성으로 모델을 학습한 결과는 없다.

#### 저장된 실행 결과

```txt
study_hours  sleep_hours  practice_count  score
0            1            6              10     47
1            2            8              15     58
2            3            5              20     60
3            4            7              25     76
4            5            8              30     87
5            2            5              12     49
6            3            8              28     73
7            5            6              22     77
8            4            6              32     79
9            1            8               8     52
```

### 각 입력과 점수의 산점도

```txt
# 1행 3열의 그래프 영역 생성
fig, axes = plt.subplots(1, 3, figsize=(16,5))

# 공부시간 + 성적
sns.scatterplot(
    data=df,
    x="study_hours",
    y="score",
    ax=axes[0]
)

# 수면시간 + 성적
sns.scatterplot(
    data=df,
    x="sleep_hours",
    y="score",
    ax=axes[1]
)

# 문제풀이 개수 + 성적
sns.scatterplot(
    data=df,
    x="practice_count",
    y="score",
    ax=axes[2]
)

plt.show()
```

1행 3열 Axes에 공부시간·수면시간·문제풀이 개수와 점수의 관계를 각각 그린다. 컬럼명은 practice\_count다. practice\_hours를 입력하면 이 표에 없는 컬럼이라 seaborn에서 해석 오류가 난다. 개별 산점도만으로 다른 입력을 통제한 효과를 판단할 수는 없다.

### 상관계수 히트맵

```txt
# 모든 컬럼 사이의 상관계수 확인
corr = df.corr()

plt.figure(figsize=(7,5))

sns.heatmap(
    corr,
    annot=True,     # 상관계수 표시
    vmin=-1,        # 최소값
    vmax=1,         # 최대값
    fmt=".2f"       # 소숫점 두자리
)

plt.show()
```

df.corr()는 여기 있는 수치형 컬럼 사이 Pearson 상관계수를 만든다. annot=True로 수치를 표시하고 fmt=".2f"로 두 자리까지 표시한다. vmin=-1과 vmax=1은 색상 범위를 고정한다. 원본에는 AppleGothic에 Unicode minus 글리프가 없다는 경고가 저장돼 있다. 계산 실패와 구분해야 하며 음수 눈금 표시를 확인한다

## 03. 검증 및 트러블슈팅

원본의 출력과 그래프를 기준으로 복습한다. AppleGothic 음수 글리프 경고는 계산 실패와 별개다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 회귀식에 공부 시간을 대입한 값과 predict 결과를 비교한다.
- [ ] MAE·MSE·RMSE·R²의 의미를 구분한다.
- [ ] SGD에서 손실 변화와 학습 횟수·학습률의 관계를 설명한다.
