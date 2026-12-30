# 2026-11-20 TIL | NumPy·Pandas 지출 데이터 분석

## 01. 학습 개요

- **학습일:** 2026-11-20
- **분류:** Python/Data-Analysis
- **핵심 키워드:** ndarray, DataFrame, 필터, 정렬, 파생 컬럼, groupby
- **한 줄 요약:** 지출 기록으로 배열 연산과 DataFrame 조회·필터·수정·그룹 집계를 실습했다.
- [전체 학습 목차](../../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1 맥에서 사전 세팅

```powershell
mkdir 03_ML
cd 03_ML
mkdir kant_pandas
cd kant_pandas
code .
uv init --no-package
uv run main.py
source .venv/bin/activate
uv add numpy pandas ipykernel
touch pandas.ipynb
```

03\_ML 안에 kant\_pandas 프로젝트를 만들고 VS Code를 열었다. uv init --no-package는 배포 패키지 빌드 설정 없이 프로젝트를 초기화한다. uv run은 프로젝트 환경을 준비해 main.py를 실행하고, source는 현재 셸에서 가상환경을 활성화한다. uv add는 의존성을 추가한다. ipykernel은 노트북의 Python 실행 커널에 필요하다. VS Code의 노트북 커널로 이 프로젝트의 .venv를 선택한다.

제시한 순서의 첫 uv run main.py는 초기 main.py 실행 단계다. NumPy와 pandas import 코드를 저장했다면 의존성 설치 후 uv run main.py를 다시 실행해 확인한다.

```py
import numpy as np
import pandas as pd

print("numpy:", np.__version__)
print("pandas:", pd.__version__)
```

각 패키지 버전을 출력한다. 실제 설치 버전은 제공되지 않아 숫자를 임의로 적지 않았다. touch는 파일을 생성하는 명령이며 .ipynb 확장자와 커널 설정은 VS Code에서 확인한다.

### 2 NumPy 배열과 리스트

```py
amounts = [3200, 1500, 15000, 6500, 32000, 4800, 10900, 1500, 2700, 3000, 18500, 7000]

print(amounts)
print("합계", sum(amounts))
print(amounts * 2)
print("===" * 3)
```

```py
합계 106600
amounts * 2 → [3200, 1500, 15000, 6500, 32000, 4800, 10900, 1500, 2700, 3000, 18500, 7000, 3200, 1500, 15000, 6500, 32000, 4800, 10900, 1500, 2700, 3000, 18500, 7000]
=========
```

리스트에 \* 2를 적용하면 목록이 두 번 이어진다. 각 금액을 두 배로 계산하려면 NumPy 배열을 사용할 수 있다.

```py
import numpy as np

arr = np.array(amounts)
arr * 2

print("합계:", arr.sum())
print("평균:", arr.mean())
print("최소:", arr.min())
print("최대:", arr.max())
print("모양:", arr.shape, "데이터 타입:", arr.dtype)
```

```py
arr * 2 → [6400, 3000, 30000, 13000, 64000, 9600, 21800, 3000, 5400, 6000, 37000, 14000]
합계: 106600
평균: 8883.333333333334
최소: 1500
최대: 32000
모양: (12,)
```

shape의 (12,)는 원소가 12개인 1차원 배열을 뜻한다. dtype은 정수형이며 비트 수는 실제 환경에서 확인한다. 노트북은 셀 마지막 표현식만 자동 표시하므로 중간의 arr \* 2를 보려면 print(arr \* 2) 또는 별도 셀을 사용한다.

```py
print(arr >= 10000)
arr[arr >= 10000]
```

```py
[False, False, True, False, True, False, True, False, False, False, True, False]
선택된 금액: [15000, 32000, 10900, 18500]
```

조건 비교로 True와 False 배열을 만들고 True 위치의 값만 고른다. 위 출력은 읽기 쉽게 리스트 형태로 표기했다.

### 3 pandas 지출 분석

```py
shops = ['편의점', '버스', '영화관', '분식집', '온라인쇼핑', '카페', '음원앱', '버스', '편의점', '웹툰', '온라인쇼핑', '분식집']
categories = ['식비', '교통', '문화', '식비', '쇼핑', '식비', '문화', '교통', '식비', '문화', '쇼핑', '식비']

print(shops)
food = 0
for c, a in zip(categories, amounts):
    if c == "식비":
        food = food + a
print(food)
```

zip으로 분류와 금액을 하나씩 묶어 식비만 더한다. 결과는 24200원이다.

```py
import pandas as pd

spend = pd.DataFrame({
    "day": [2, 3, 4, 5, 7, 9, 12, 14, 16, 19, 20, 25],
    "shop": shops,
    "category": categories,
    "amount": amounts
})
spend.head(5)
spend.info()
# print(spend.shape)
```

| index | day | shop | category | amount |
| --- | --- | --- | --- | --- |
| 0 | 2 | 편의점 | 식비 | 3200 |
| 1 | 3 | 버스 | 교통 | 1500 |
| 2 | 4 | 영화관 | 문화 | 15000 |
| 3 | 5 | 분식집 | 식비 | 6500 |
| 4 | 7 | 온라인쇼핑 | 쇼핑 | 32000 |

처음 5행은 위 표와 같다. 생성 직후 shape는 (12, 4)이며 각 컬럼에 결측치 없는 값이 12개씩 있다. day와 amount는 정수, shop과 category는 문자열이다. 문자열 dtype 표시와 메모리 사용량은 pandas 버전에 따라 달라진다. head와 info를 같은 셀에 실행하면 head 결과는 자동 표시되지 않을 수 있어 head(5)를 별도 셀에서 실행하거나 display(spend.head(5))를 사용한다.

```py
spend["amount"]
print("합계:", spend["amount"].sum())
print("평균:", round(spend["amount"].mean(), 2))
```

합계는 106,600원이고 평균은 8,883.33원이다. 한 컬럼을 고르면 Series가 반환된다.

```py
spend[["shop", "amount"]]
```

| index | shop | amount |
| --- | --- | --- |
| 0 | 편의점 | 3200 |
| 1 | 버스 | 1500 |
| 2 | 영화관 | 15000 |
| 3 | 분식집 | 6500 |
| 4 | 온라인쇼핑 | 32000 |
| 5 | 카페 | 4800 |
| 6 | 음원앱 | 10900 |
| 7 | 버스 | 1500 |
| 8 | 편의점 | 2700 |
| 9 | 웹툰 | 3000 |
| 10 | 온라인쇼핑 | 18500 |
| 11 | 분식집 | 7000 |

여러 컬럼은 컬럼명 리스트를 대괄호 안에 넣는다. spend\["shop", "amounts"\]는 튜플 키로 해석되고 현재 구조에서 실패한다. 실제 컬럼명은 amount다.

```py
spend["category"] == "문화"
```

```py
[False, False, True, False, False, False, True, False, False, True, False, False]
```

```py
spend[spend["category"] == "문화"]
```

| index | day | shop | category | amount |
| --- | --- | --- | --- | --- |
| 2 | 4 | 영화관 | 문화 | 15000 |
| 6 | 12 | 음원앱 | 문화 | 10900 |
| 9 | 19 | 웹툰 | 문화 | 3000 |

```py
spend[spend["amount"] >= 10_000]
```

| index | day | shop | category | amount |
| --- | --- | --- | --- | --- |
| 2 | 4 | 영화관 | 문화 | 15000 |
| 4 | 7 | 온라인쇼핑 | 쇼핑 | 32000 |
| 6 | 12 | 음원앱 | 문화 | 10900 |
| 10 | 20 | 온라인쇼핑 | 쇼핑 | 18500 |

```py
spend[(spend["category"] == "식비") & (spend["amount"] >= 5000)]
```

| index | day | shop | category | amount |
| --- | --- | --- | --- | --- |
| 3 | 5 | 분식집 | 식비 | 6500 |
| 11 | 25 | 분식집 | 식비 | 7000 |

&는 행별 AND, \|는 행별 OR다. 각 조건을 괄호로 감싼다. 10\_000은 가독성을 위한 표기로 10000과 같다.

```py
top3 = spend.sort_values("amount", ascending=False).head(3)
top3
```

| index | day | shop | category | amount |
| --- | --- | --- | --- | --- |
| 4 | 7 | 온라인쇼핑 | 쇼핑 | 32000 |
| 10 | 20 | 온라인쇼핑 | 쇼핑 | 18500 |
| 2 | 4 | 영화관 | 문화 | 15000 |

금액 내림차순 정렬 후 3행을 고른다. 원래 인덱스가 유지되며 이 코드는 spend 자체의 순서를 변경하지 않는다.

### 4 금액 수정과 그룹 집계

```py
spend["point"] = spend["amount"] // 100
spend.head(5)
print(spend["point"].sum())
spend
```

| index | day | shop | category | amount | point |
| --- | --- | --- | --- | --- | --- |
| 0 | 2 | 편의점 | 식비 | 3200 | 32 |
| 1 | 3 | 버스 | 교통 | 1500 | 15 |
| 2 | 4 | 영화관 | 문화 | 15000 | 150 |
| 3 | 5 | 분식집 | 식비 | 6500 | 65 |
| 4 | 7 | 온라인쇼핑 | 쇼핑 | 32000 | 320 |
| 5 | 9 | 카페 | 식비 | 4800 | 48 |
| 6 | 12 | 음원앱 | 문화 | 10900 | 109 |
| 7 | 14 | 버스 | 교통 | 1500 | 15 |
| 8 | 16 | 편의점 | 식비 | 2700 | 27 |
| 9 | 19 | 웹툰 | 문화 | 3000 | 30 |
| 10 | 20 | 온라인쇼핑 | 쇼핑 | 18500 | 185 |
| 11 | 25 | 분식집 | 식비 | 7000 | 70 |

100원마다 1포인트를 부여한다. //는 몫, %는 나머지 연산이다. 수정 전 총 포인트는 1066점이다.

```py
spend.loc[2, "amount"] = 14000
spend["point"] = spend["amount"] // 100
spend.head(3)
```

| index | day | shop | category | amount | point |
| --- | --- | --- | --- | --- | --- |
| 0 | 2 | 편의점 | 식비 | 3200 | 32 |
| 1 | 3 | 버스 | 교통 | 1500 | 15 |
| 2 | 4 | 영화관 | 문화 | 14000 | 140 |

loc\[2, "amount"\]는 인덱스 라벨 2의 금액을 수정한다. 현재 기본 인덱스에서는 세 번째 행이다. point는 앞서 계산해 저장한 컬럼이므로 다시 계산했다. 수정 후 합계는 105600원, 평균은 8800.00원, 총 포인트는 1056점이다.

```py
spend.groupby("category")["amount"].sum()

spend.groupby("category")["amount"].sum().sort_values(ascending=False)
```

| category | amount |
| --- | --- |
| 쇼핑 | 50500 |
| 문화 | 27900 |
| 식비 | 24200 |
| 교통 | 3000 |

위 표는 금액 수정 후 합계를 내림차순으로 정렬한 결과다. 정렬 전 groupby 결과는 category가 인덱스인 Series다. 문화 합계는 수정 전보다 1,000원 줄었다.

```py
spend["category"].value_counts()
```

| category | 건수 |
| --- | --- |
| 식비 | 5 |
| 문화 | 3 |
| 교통 | 2 |
| 쇼핑 | 2 |

value\_counts는 분류별 행 수를 센다. 금액 합계와 구분해 읽는다. 동률인 교통과 쇼핑의 표시 순서는 구현과 데이터 조건에 따라 달라질 수 있다.

### 5 플레이리스트 자습

가상 음악 재생 기록 8곡으로 표 만들기, 합계, 조건 선택, 정렬, 그룹 집계를 혼자 적용했다. 미션 설명에는 저장도 언급돼 있지만 제시된 과제와 작성 코드에는 저장 단계가 없어 아래 CSV 예시를 추가 학습으로 표시했다.

```py
playlist = pd.DataFrame({
    "title": ['봄바람', 'Run Up', '새벽 감성', 'Neon City', '첫눈', 'Jump!', '바다 소리', 'Fire Dance'],
    "genre": ['발라드', '댄스', '발라드', '힙합', '발라드', '댄스', '인디', '댄스'],
    "plays": [12, 35, 8, 22, 15, 28, 5, 19]
})
playlist
```

| index | title | genre | plays |
| --- | --- | --- | --- |
| 0 | 봄바람 | 발라드 | 12 |
| 1 | Run Up | 댄스 | 35 |
| 2 | 새벽 감성 | 발라드 | 8 |
| 3 | Neon City | 힙합 | 22 |
| 4 | 첫눈 | 발라드 | 15 |
| 5 | Jump! | 댄스 | 28 |
| 6 | 바다 소리 | 인디 | 5 |
| 7 | Fire Dance | 댄스 | 19 |

```py
playlist["plays"]
print("이번 달 총 재생 수:", playlist["plays"].sum())
```

총 재생 수는 144회다.

```py
playlist[playlist["plays"] >= 20]
```

| index | title | genre | plays |
| --- | --- | --- | --- |
| 1 | Run Up | 댄스 | 35 |
| 3 | Neon City | 힙합 | 22 |
| 5 | Jump! | 댄스 | 28 |

```py
top3 = playlist.sort_values("plays", ascending=False).head(3)
top3
```

| index | title | genre | plays |
| --- | --- | --- | --- |
| 1 | Run Up | 댄스 | 35 |
| 5 | Jump! | 댄스 | 28 |
| 3 | Neon City | 힙합 | 22 |

```py
playlist.groupby("genre")["plays"].sum().sort_values(ascending=False)
```

| genre | plays |
| --- | --- |
| 댄스 | 82 |
| 발라드 | 35 |
| 힙합 | 22 |
| 인디 | 5 |

```py
playlist[(playlist["genre"] == "발라드") & (playlist["plays"] >= 10)]
```

| index | title | genre | plays |
| --- | --- | --- | --- |
| 0 | 봄바람 | 발라드 | 12 |
| 4 | 첫눈 | 발라드 | 15 |

## 03. 검증 및 트러블슈팅

원문 표와 계산 결과를 비교한다. 수정 전후의 DataFrame을 구분하고 필터 조건 괄호를 확인한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] Python 리스트와 NumPy 배열에 같은 숫자를 더했을 때 차이를 확인한다.
- [ ] DataFrame 조건 필터와 정렬, 파생 금액 컬럼을 다시 만든다.
- [ ] 그룹별 합계를 계산해 원래 전체 합계와 비교한다.
