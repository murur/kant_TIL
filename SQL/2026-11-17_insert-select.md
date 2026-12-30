# 2026-11-17 TIL | PostgreSQL 데이터 입력·SELECT 조건 조회

## 01. 학습 개요

- **학습일:** 2026-11-17
- **분류:** SQL
- **핵심 키워드:** INSERT, 복합 기본 키, FK, SELECT, DISTINCT, WHERE
- **한 줄 요약:** 수강 신청과 강사 테이블을 연결하고 시드 데이터를 활용해 조회 조건과 계산 열을 실습했다.
- [전체 학습 목차](../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1. 수강 신청 테이블과 복합 기본 키

```sql
CREATE TABLE enrollments
(
    member_id    INT NOT NULL REFERENCES members (member_id),
    course_id    INT NOT NULL REFERENCES courses (course_id),
    enroll_month CHAR(7) NOT NULL,
    status       VARCHAR(10) NOT NULL,
    pay_amount   NUMERIC(10,2) NOT NULL CHECK (pay_amount >= 0),
    PRIMARY KEY (member_id, course_id, enroll_month)
);
```

회원과 강좌 번호는 각각 기존 테이블을 참조한다. 신청 월은 '2026-11'처럼 저장하고, 상태는 '수료'나 '수강중' 같은 값으로 기록한다. NUMERIC(10,2)는 전체 10자리 중 소수점 아래 2자리까지 저장하고, CHECK는 음수 결제 금액을 막는다. CHAR(7)은 문자열 길이를 지정하며 월 형식 검사는 별도 제약이 필요하다.

```sql
INSERT INTO enrollments VALUES (1, 1, '2026-11', '수료', 50000);
INSERT INTO enrollments VALUES (2, 2, '2026-10', '수료', 70000);
INSERT INTO enrollments VALUES (2, 2, '2026-10', '수료', 60000);
```

복합 기본 키는 회원·강좌·신청 월의 조합으로 신청을 구분한다. 두 번째 INSERT가 성공했다면 세 번째는 금액이 달라도 키가 같아 중복 오류가 난다. 같은 회원은 다음 달에 같은 강좌를 다시 신청할 수 있다. 기존 금액을 고칠 때는 세 키를 WHERE에 지정한다.

```sql
UPDATE enrollments
SET pay_amount = 60000
WHERE member_id = 2
  AND course_id = 2
  AND enroll_month = '2026-10';
```

### 2. 강사 테이블과 담당 강사 연결

수업 코드는 전날 스키마의 sports\_id를 사용했다.

```sql
CREATE TABLE instructors
(
    instructor_id SERIAL PRIMARY KEY,
    name          VARCHAR(20) NOT NULL,
    sports_id     INT NOT NULL REFERENCES sports (sports_id),
    phone         VARCHAR(20),
    hire_date     DATE NOT NULL
);

INSERT INTO instructors (name, sports_id, phone, hire_date)
VALUES
    ('홍길동', 1, '010-0000-0000', '2025-01-01'),
    ('전우치', 2, '010-0000-0000', '2025-01-10');

ALTER TABLE courses
ADD COLUMN instructor_id INT REFERENCES instructors (instructor_id);
```

강사의 담당 종목은 외래 키로 연결한다. VALUES에 행을 쉼표로 나열하면 한 번에 여러 강사를 등록할 수 있다. ALTER TABLE은 기존 courses에 담당 강사 번호를 추가한다. 이 컬럼에는 NOT NULL 제약이 없어서 미배정 강좌를 NULL로 둘 수 있다.

수업 원문의 DROP과 REFERENCES에는 단수형 instructor가 적혀 있었다. 실제 테이블은 복수형 instructors다. 위에는 참조명을 복수형으로 수정하고, 삭제문은 실행용 예제에서 뺐다. DROP TABLE에 CASCADE를 붙이면 참조 제약도 함께 삭제될 수 있다.

### 3. 시드 데이터와 오류 확인

시드 파일에 적힌 INSERT 행은 종목 4개, 강사 8명, 강좌 14개, 회원 60명, 사물함 배정 18건, 수강 신청 200건이다. 종목은 수영, 헬스, 골프연습, 스포츠댄스다.

- 종목 키는 기존 수업 코드에서 sports\_id, 시드에서는 sport\_id다.
- 사물함 배정일은 전날 코드에서 asign\_date, 시드에서는 assign\_date다.
- 시드의 courses에는 instructor\_id가 생성문에 포함돼 있다.
- 시드의 pay\_amount는 DEFAULT 0을 적용한다. NOT NULL이 없으므로 명시적인 NULL 입력도 가능하다.

파일 상단의 TRUNCATE는 주석이고, 실제 실행문은 DROP DATABASE sportscenter로 시작한다. 데이터베이스를 초기화할 때만 postgres DB에 연결해 실행한다.

#### 터미널 오류 확인

- relation "instructors" does not exist가 나오면 연결된 DB와 CREATE TABLE 성공 여부부터 확인한다.
- column "sport\_id" of relation "courses" does not exist가 나오면 courses의 컬럼명을 확인한다. 기존 테이블의 sports\_id와 시드의 sport\_id가 다를 때 발생한다.

```sql
\conninfo
\dt
\d courses
\d instructors
\d enrollments
```

위 명령은 psql에서 실행한다. 오류 해결 여부는 수정 후 명령을 다시 실행해 확인한다.

### 4. SELECT 조회 실습

#### 별칭과 계산 열

```sql
SELECT course_name AS 강좌명,
       fee AS 수강료,
       fee * 3 AS "3개월치수강료"
FROM courses
LIMIT 5;
```

AS는 조회 결과의 열 이름을 붙인다. fee \* 3은 조회 시에 계산한다. LIMIT 5는 최대 다섯 행을 반환한다. 강좌 번호 순으로 동일한 다섯 행을 보려면 LIMIT 앞에 ORDER BY course\_id를 추가한다.

#### DISTINCT로 중복 제거

```sql
SELECT DISTINCT region FROM members;
SELECT DISTINCT sport_id, level FROM courses;
```

첫 쿼리는 지역을 한 번씩 보여준다. 두 번째는 종목과 수준의 **조합**을 한 번씩 보여준다. sport\_id는 시드 기준 컬럼명이다.

#### WHERE와 COUNT

```sql
SELECT * FROM members WHERE member_id <= 7;
SELECT * FROM members WHERE region = '마포구';
SELECT * FROM members WHERE email IS NULL;
SELECT COUNT(*) AS "E-MAIL 미기재" FROM members WHERE email IS NULL;
SELECT * FROM members WHERE birth_year BETWEEN 1995 AND 2000;
SELECT * FROM courses WHERE course_id IN (1, 5, 10);
SELECT * FROM members WHERE name LIKE '김%';
```

- 비교 연산자는 7 이하 회원 번호처럼 값의 범위를 지정한다. 등호로 마포구 회원을 찾는다.
- IS NULL로 이메일 미기재 회원을 찾고 COUNT(\*)로 해당 행을 센다.
- BETWEEN은 1995년과 2000년을 모두 포함한다.
- IN은 지정한 번호 중 하나와 일치하는 행을 찾는다.
- LIKE '김%'는 김으로 시작하는 이름을 찾는다. %는 뒤에 문자가 0개 이상 올 수 있다는 뜻이다.

## 03. 검증 및 트러블슈팅

시드 삽입 순서와 복합 키 중복, 컬럼명 및 실제 조회 결과를 확인한다. 같은 월의 동일 신청이 중복되지 않도록 키를 설계한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 회원·강좌·신청월의 복합 키가 필요한 이유를 설명한다.
- [ ] DISTINCT, BETWEEN, IN, LIKE, IS NULL 각각의 결과를 비교한다.
- [ ] COUNT(*)와 WHERE 조건을 조합해 이메일 미기재 회원을 조회한다.
