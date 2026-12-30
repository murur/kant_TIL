# 2026-11-23 TIL | Pandas 타이타닉 통계·결측치 처리

## 01. 학습 개요

- **학습일:** 2026-11-23
- **분류:** Python/Data-Analysis
- **핵심 키워드:** shape, info, describe, isnull, fillna, category
- **한 줄 요약:** 타이타닉 데이터의 구조와 기초 통계를 확인하고 평균·최빈값·범주로 결측치를 처리했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1 라이브러리와 데이터 준비

```txt
import pandas as pd
import numpy as np
import seaborn as sns

print("pandas:", pd.__version__, "numpy:", np.__version__,
      "seaborn:", sns.__version__)
```

공유한 환경의 버전 출력은 다음과 같다. 다른 환경에서도 같은 버전이라는 의미는 아니다.

```txt
pandas: 3.1.1  numpy: 2.5.5  seaborn: 0.13.2
```

```txt
df = sns.load_dataset("titanic")
df.head(5)
```

head(5)로 처음 다섯 행을 확인했다. 각 행은 승객 한 명의 기록이다. 아래는 읽기 편하게 주요 컬럼만 발췌한 결과다. 원래 head 결과에는 15개 컬럼이 있다.

| 인덱스 | survived | pclass | sex | age | fare | embark\_town |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 3 | male | 22.0 | 7.2500 | Southampton |
| 1 | 1 | 1 | female | 38.0 | 71.2833 | Cherbourg |
| 2 | 1 | 3 | female | 26.0 | 7.9250 | Southampton |
| 3 | 1 | 1 | female | 35.0 | 53.1000 | Southampton |
| 4 | 0 | 3 | male | 35.0 | 8.0500 | Southampton |

survived는 생존 여부, pclass는 객실 등급, age는 나이, fare는 운임이다. 이 자료의 fare를 원화 금액으로 읽으면 안 된다.

### 2 데이터 크기와 자료형

```txt
df.shape
df.info()
```

shape는 (891, 15)다. 승객 기록 891행과 컬럼 15개가 있다. info는 컬럼별 결측치가 아닌 값의 개수와 자료형을 보여준다.

| 컬럼 | Non-Null Count | Dtype |
| --- | --- | --- |
| survived | 891 | int64 |
| pclass | 891 | int64 |
| sex | 891 | str |
| age | 714 | float64 |
| sibsp | 891 | int64 |
| parch | 891 | int64 |
| fare | 891 | float64 |
| embarked | 889 | str |
| class | 891 | category |
| who | 891 | str |
| adult\_male | 891 | bool |
| deck | 203 | category |
| embark\_town | 889 | str |
| alive | 891 | str |
| alone | 891 | bool |

공유한 출력의 자료형 개수는 bool 2개, category 2개, float64 2개, int64 4개, str 5개이며 메모리 사용량은 80.7 KB다. age의 유효값이 714개라는 것은 나머지 177개가 비어 있다는 뜻이다.

### 3 기초 통계 확인

```txt
df.describe()
```

| 통계 | survived | pclass | age | sibsp | parch | fare |
| --- | --- | --- | --- | --- | --- | --- |
| count | 891 | 891 | 714 | 891 | 891 | 891 |
| mean | 0.383838 | 2.308642 | 29.699118 | 0.523008 | 0.381594 | 32.204208 |
| std | 0.486592 | 0.836071 | 14.526497 | 1.102743 | 0.806057 | 49.693429 |
| min | 0 | 1 | 0.42 | 0 | 0 | 0 |
| 25% | 0 | 2 | 20.125 | 0 | 0 | 7.9104 |
| 50% | 0 | 3 | 28 | 0 | 0 | 14.4542 |
| 75% | 1 | 3 | 38 | 1 | 0 | 31 |
| max | 1 | 3 | 80 | 8 | 6 | 512.3292 |

count는 유효값 개수, mean은 평균, std는 표준편차다. 25%, 50%, 75%는 사분위수이며 50%가 중앙값이다. 최초 데이터에서 나이 평균은 약 29.7세, 중앙값은 28세다. 평균과 중앙값은 서로 다른 통계량이다.

### 4 결측치 탐색

```txt
df.isnull().sum()
```

isnull은 각 셀이 비어 있는지를 True와 False로 나타낸다. 열별 sum을 계산하면 True인 셀의 개수를 센다. 이번에 결측치가 있던 컬럼은 다음과 같다. 나머지 10개 컬럼의 결측치는 모두 0개다.

| 컬럼 | 결측치 수 |
| --- | --- |
| age | 177 |
| embarked | 2 |
| deck | 688 |
| embark\_town | 2 |

```txt
empty_age = df["age"].isnull()
print("나이 빈칸:", empty_age.sum(), "명")
df.loc[empty_age, ["sex", "age", "class"]].head()
```

```txt
나이 빈칸: 177 명
```

| 인덱스 | sex | age | class |
| --- | --- | --- | --- |
| 5 | male | NaN | Third |
| 17 | male | NaN | Second |
| 19 | female | NaN | Third |
| 26 | male | NaN | Third |
| 28 | female | NaN | Third |

empty\_age는 결측치였던 행을 기억하는 불리언 마스크다. 이후 값을 채운 뒤에도 이 변수를 덮어쓰지 않으면 원래 빈칸이었던 승객을 확인할 수 있다.

### 5 나이를 평균으로 채우기

```txt
print("평균:", round(df["age"].mean(), 2))
print("중앙값:", round(df["age"].median(), 2))

mean_age = df["age"].mean()
df.loc[:, "age"] = df["age"].fillna(mean_age)

df.loc[empty_age, ["sex", "age", "class"]].head()
```

fillna는 결측치만 지정한 값으로 채운다. 이 코드는 약 29.699118이라는 실제 평균을 저장한다. print에 사용한 round는 출력값을 반올림하며 mean\_age 자체를 반올림하지 않는다. loc\[:, "age"\]의 :는 모든 행을 뜻한다.

| 인덱스 | sex | age | class |
| --- | --- | --- | --- |
| 5 | male | 29.699118 | Third |
| 17 | male | 29.699118 | Second |
| 19 | female | 29.699118 | Third |
| 26 | male | 29.699118 | Third |
| 28 | female | 29.699118 | Third |

#### 중앙값 출력에서 확인할 점

공유한 셀 출력에는 평균 29.7, 중앙값 29.7이 표시돼 있다. 그러나 앞의 최초 describe에서 중앙값은 28이었다. 평균 대체 셀을 실행하고 같은 셀을 다시 실행했을 가능성이 있다. 정확한 실행 이력은 출력만으로 확정할 수 없다.

최초 데이터에서 셀을 한 번 실행하면 채우기 전 print는 평균 29.7, 중앙값 28.0을 보여줘야 한다. 평균으로 177개 값을 채운 뒤에는 분포가 달라져 중앙값이 29.699118로 바뀔 수 있다. 변경 전 통계를 확인하려면 데이터를 새로 불러와 계산한다.

```txt
# 변경 전 통계 확인용 추가 예시
raw = sns.load_dataset("titanic")
print(round(raw["age"].mean(), 2))    # 29.7
print(round(raw["age"].median(), 2))  # 28.0
```

평균 대체는 빈칸을 채우는 한 방법이다. 빈칸 승객의 실제 나이를 복원한 것은 아니며 평균 부근에 값이 몰리게 된다.

### 6 탑승 항구를 최빈값으로 채우기

```txt
df["embark_town"].value_counts(dropna=False)
```

| embark\_town | 인원 |
| --- | --- |
| Southampton | 644 |
| Cherbourg | 168 |
| Queenstown | 77 |
| NaN | 2 |

value\_counts는 값별 개수를 센다. dropna=False로 결측치도 집계에 포함한다.

```txt
mode_town = df["embark_town"].mode()[0]
print("최빈값:", mode_town)

df.loc[:, "embark_town"] = df["embark_town"].fillna(mode_town)
df["embark_town"].value_counts(dropna=False)
```

```txt
최빈값: Southampton
```

| embark\_town | 채운 후 인원 |
| --- | --- |
| Southampton | 646 |
| Cherbourg | 168 |
| Queenstown | 77 |

mode는 가장 많이 등장한 값을 Series로 반환한다. 여기서는 첫 원소 \[0\]을 골랐다. 빈칸 2개를 Southampton으로 채워 해당 인원이 644명에서 646명이 됐다.

### 7 embarked 코드 연결

```txt
df.loc[:, "embarked"] = df["embark_town"].str[0]
df[["embarked", "embark_town"]].isnull().sum()
```

| 컬럼 | 남은 결측치 |
| --- | --- |
| embarked | 0 |
| embark\_town | 0 |

str\[0\]은 각 문자열의 첫 글자를 추출한다. 이번 데이터에서는 Southampton은 S, Cherbourg는 C, Queenstown은 Q로 연결된다. 이 코드는 embarked 전체를 다시 계산한다. 다른 데이터에서 항구의 첫 글자가 겹칠 수 있으므로 이 관계를 항상 일반화할 수는 없다.

```txt
df
```

전체 조회 결과는 891행 × 15열로 유지된다. 아래는 공유한 변경 후 출력의 일부다.

| 인덱스 | sex | age | fare | embarked | embark\_town |
| --- | --- | --- | --- | --- | --- |
| 886 | male | 27 | 13 | S | Southampton |
| 887 | female | 19 | 30 | S | Southampton |
| 888 | female | 29.699118 | 23.45 | S | Southampton |
| 889 | male | 26 | 30 | C | Cherbourg |
| 890 | male | 32 | 7.75 | Q | Queenstown |

### 8 범주형 deck 처리

deck은 category 자료형이고, 원래 범주에는 A부터 G까지 있다. Unknown으로 결측치를 채우려면 먼저 범주에 Unknown을 추가해야 한다.

공유한 코드에서는 add\_categories와 fillna 줄이 모두 주석인데 결과에는 Unknown이 688개 나온다. 앞서 해당 변환을 실행했거나 생략된 실행 셀이 있었을 가능성이 있다. 아래는 처음 불러온 데이터에서 변환을 재현하는 코드다.

```txt
df["deck"] = df["deck"].cat.add_categories("Unknown").fillna("Unknown")

print(df["deck"].cat.categories.to_list())
print(df["deck"].value_counts())
```

```txt
['A', 'B', 'C', 'D', 'E', 'F', 'G', 'Unknown']
```

| deck | 인원 |
| --- | --- |
| Unknown | 688 |
| C | 59 |
| B | 47 |
| D | 33 |
| E | 32 |
| A | 15 |
| F | 13 |
| G | 4 |

add\_categories는 범주를 추가하고 fillna는 실제 빈칸을 채운다. 이미 Unknown이 추가된 상태에서 같은 add\_categories를 다시 실행하면 범주 중복 오류가 날 수 있다. 여러 번 실행할 수 있게 보완하면 다음과 같다. 이 조건문은 복습용으로 추가한 예시다.

```txt
if "Unknown" not in df["deck"].cat.categories:
    df["deck"] = df["deck"].cat.add_categories("Unknown")
df["deck"] = df["deck"].fillna("Unknown")
```

cat.remove\_categories("Unknown")은 해당 범주를 제거한다. 이미 그 값이 들어 있는 행은 결측치로 바뀔 수 있으므로 범주 추가의 취소 용도로 무심코 실행하지 않는다.

### 9 최종 확인과 노트북 실행 순서

```txt
df.isnull().sum()
```

| 컬럼 | 최종 결측치 수 |
| --- | --- |
| survived | 0 |
| pclass | 0 |
| sex | 0 |
| age | 0 |
| sibsp | 0 |
| parch | 0 |
| fare | 0 |
| embarked | 0 |
| class | 0 |
| who | 0 |
| adult\_male | 0 |
| deck | 0 |
| embark\_town | 0 |
| alive | 0 |
| alone | 0 |

공유한 최종 출력에서는 모든 컬럼의 결측치가 0개다. 이는 deck 대체까지 반영된 상태의 결과다. 화면에 남은 주석 코드만 처음부터 실행하면 deck 결측치 688개는 그대로 남는다.

#### 재현할 때 실행 순서

1. 데이터를 새로 불러온다.
2. shape, info, describe와 결측치 수를 확인한다.
3. empty\_age를 만들고 변경 전 평균과 중앙값을 확인한다.
4. age를 평균으로 채운다.
5. embark\_town을 최빈값으로 채우고 embarked를 연결한다.
6. deck에 Unknown을 추가하고 빈칸을 채운다.
7. 최종 결측치 수와 shape를 확인한다.

데이터 재로딩 없이 empty\_age = df\["age"\].isnull()을 다시 실행하면 대체 후에는 모두 False가 돼 이전 결측 행을 찾을 수 없다. 원본과 처리본을 구분하려면 아래처럼 복사해 작업할 수 있다. 이 역시 추가 복습 예시다.

```txt
raw = sns.load_dataset("titanic")
df = raw.copy()
```

## 03. 검증 및 트러블슈팅

대체 전과 대체 후 통계를 구분하고 결측 행 마스크는 원본에서 먼저 만든다. 원문은 데이터셋을 다시 불러오는 재현 순서를 제공한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] shape, info, describe의 목적을 각각 설명한다.
- [ ] age의 평균 대체 전후 결측 수와 통계를 비교한다.
- [ ] 범주형 deck의 Unknown을 추가할 때 카테고리와 dtype을 확인한다.
