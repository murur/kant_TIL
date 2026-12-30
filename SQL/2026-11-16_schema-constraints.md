# 2026-11-16 TIL | PostgreSQL 테이블 설계·PK·FK·제약조건

## 01. 학습 개요

- **학습일:** 2026-11-16
- **분류:** SQL
- **핵심 키워드:** Docker Compose, CREATE TABLE, PK, FK, UNIQUE, RETURNING
- **한 줄 요약:** 회원관리 DB에서 회원·종목·강좌·사물함을 연결하며 기본 키, 외래 키, UNIQUE 등을 학습했다.
- [전체 학습 목차](../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1. 맥에서 Colima를 실행하고 실습 파일 만들기

Colima와 Docker Compose가 설치된 맥에서 다시 따라 할 수 있도록 명령을 정리했다. 폴더와 파일 이름은 복습용 예시다.

```powershell
colima start
colima status

mkdir -p sportscenter
cd sportscenter
touch compose.yaml sportscenter.sql
```

`colima start`로 Docker를 실행할 환경을 시작하고, `colima status`로 실행 상태를 확인한다. 실습 폴더를 만든 뒤 `compose.yaml`에는 PostgreSQL 컨테이너 설정을, `sportscenter.sql`에는 수업 SQL을 저장한다.

### 2. Docker Compose로 PostgreSQL 실행하기

공개용 TIL에서는 수업 YAML의 비밀번호를 환경 변수로 바꿨다. `compose.yaml`과 같은 폴더에 `.env`를 만들고 `POSTGRES_PASSWORD=실습용비밀번호` 형식으로 값을 설정한다. `.env`는 Git에 올리지 않는다.

```yaml
# 생활체육 회원관리 실습용 PostgreSQL
name: sportscenter

services:
  db:
    container_name: sportscenter-db
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql

volumes:
  pgdata:
```

| 설정 | 실습에서 하는 일 |
| --- | --- |
| `name: sportscenter` | Compose 프로젝트 이름을 지정한다. |
| `services.db` | PostgreSQL 서비스의 이름을 `db`로 지정한다. |
| `container_name: sportscenter-db` | 실행되는 컨테이너의 이름을 지정한다. |
| `image: postgres:18` | PostgreSQL 18 이미지를 사용한다. |
| `"5432:5432"` | 맥의 5432번 포트를 컨테이너의 5432번 포트에 연결한다. |
| `pgdata:/var/lib/postgresql` | PostgreSQL 18의 데이터 경로에 이름 있는 볼륨을 연결해 컨테이너를 다시 만들어도 데이터를 유지할 수 있게 한다. |

`compose.yaml`이 있는 폴더에서 컨테이너를 실행하고 `psql`에 접속한다.

```powershell
docker compose up -d
docker compose ps
docker compose exec db psql -U postgres -d postgres
```

`up -d`는 서비스를 백그라운드에서 실행한다. `docker compose exec db`에서 `db`는 YAML에 적은 **서비스 이름**이고, `-d postgres`는 처음 접속할 **데이터베이스 이름**이다.

### 3. `sportscenter` 데이터베이스 만들기

아래 SQL은 수업 원문을 구간별로 나눴다. 주석과 컬럼명은 수업 자료의 표기를 따랐다.

```sql
-- 데이터 베이스 생성(DDL Data Definition Lauguage)
CREATE DATABASE sportscenter;
```

`CREATE DATABASE`와 `CREATE TABLE`은 데이터베이스 구조를 정의하는 \*\*DDL(Data Definition Language)\*\*이다.

데이터베이스를 만들면 `psql`에서 접속 대상을 바꾼다. 이후 테이블 생성문과 데이터 등록문을 `sportscenter`에서 실행한다.

```powershell
\c sportscenter
```

`\c`는 `psql` 명령이다. GUI에서 실습할 경우 접속 데이터베이스를 `sportscenter`로 선택하면 된다.

### 4. 회원 테이블 생성과 회원 등록

#### `members` 테이블 만들기

```sql
-- 회원 테이블 tbs_테이블명, viw_뷰명 (DDL)

CREATE Table members
(
    member_id   SERIAL      PRIMARY KEY,
    name        VARCHAR(30) NOT NULL,
    gender      CHAR(1)     NOT NULL,
    birth_year  SMALLINT    NOT NULL,
    phone       VARCHAR(20),
    email       VARCHAR(50),
    region      VARCHAR(10),
    join_date   DATE        NOT NULL
);
```

`member_id`는 회원 한 명을 구분하는 \*\*기본 키(Primary Key)\*\*다. 이름이 같아도 `member_id`로 구분할 수 있고, `SERIAL`로 선언했으므로 등록할 때 번호를 생략하면 자동으로 발급된다.

`NOT NULL`이 붙은 이름, 성별, 출생 연도, 가입일은 필수 입력값이다. 전화번호, 이메일, 지역은 비워 둘 수 있다. 전화번호를 `VARCHAR`로 저장하면 앞자리 `0`과 하이픈을 보존할 수 있다.

#### `INSERT` 작성 방식 살펴보기

```sql
-- 회원 등록
-- INSERT INTO members (컬럼1, 컬럼2, 컬럼3) VALUES (컬럼1값, 컬럼2값, 컬럼3값);
-- INSERT INTO members VALUES (모든 컬럼, , , , );
-- INSERT INTO members SELECT * FROM WHERE ~~~

-- INSERT INTO members (컬럼1, 컬럼2, 컬럼3)
-- VALUES
-- (컬럼1값, 컬럼2값, 컬럼3값),
-- (컬럼1값, 컬럼2값, 컬럼3값),
-- (컬럼1값, 컬럼2값, 컬럼3값),
-- (컬럼1값, 컬럼2값, 컬럼3값)
```

- **컬럼을 명시하는 방식**은 컬럼 목록과 값 목록의 순서를 맞춘다.
- **컬럼 목록을 생략하는 방식**은 테이블에 정의된 컬럼 순서대로 값이 들어간다.
- \*\`VALUES (...), (...)\`\*\*를 쓰면 여러 행을 한 문장으로 등록할 수 있다.
- \*\`INSERT ... SELECT\`\*\*는 조회 결과를 등록할 때 사용한다. 수업 주석의 `SELECT * FROM WHERE ~~~`는 형태를 적어 둔 메모다. 실제 쿼리에서는 `FROM` 뒤에 조회할 테이블을 지정한다.

#### 김하늘 회원 등록하기

```sql
-- DML : Data Manipulate Lauguage
INSERT INTO members
(
    name,
    gender,
    birth_year,
    phone,
    email,
    region,
    join_date
)
VALUES
(
    '김하늘',
    'F',
    1995,
    '010-0000-0000',
    'haneul@example.com',
    '마포구',
    '2026-09-01'
);
```

`INSERT`는 데이터를 조작하는 \*\*DML(Data Manipulation Language)\*\*에 해당한다. 이 구문은 입력할 컬럼 일곱 개를 지정해 김하늘 회원을 등록한다. `member_id`는 자동으로 발급되므로 목록에서 생략했다.

### 5. 종목과 개설 강좌 연결하기

#### `sports` 테이블 만들고 종목 등록하기

```sql
-- 종목 개설강좌 목록

CREATE Table sports
(
    sports_id   SERIAL     PRIMARY KEY,
    sport_name VARCHAR(20) NOT NULL
);

INSERT INTO sports (sport_name) VALUES ('수영');
INSERT INTO sports (sport_name) VALUES ('헬스');
```

`sports`에는 센터가 운영하는 종목을 저장한다. 수영과 헬스를 한 행씩 등록하면 각각 `sports_id`가 발급된다. 강좌를 등록할 때 이 번호로 어느 종목에 속하는지 연결한다.

#### `courses` 테이블 만들기

```sql
-- 개설 강좌
CREATE TABLE courses
(
    course_id       SERIAL      PRIMARY KEY,
    sports_id       INT         NOT NULL REFERENCES sports (sports_id), -- 외래키 (Foregn Key)
    course_name     VARCHAR(30) NOT NULL,
    level           VARCHAR(10) NOT NULL,
    class_days      VARCHAR(10) NOT NULL,
    start_time      TIME        NOT NULL,
    capacity        SMALLINT    NOT NULL,
    fee             INT         NOT NULL
);
```

`course_id`는 강좌 자체를 구분하는 기본 키다. `sports_id`는 `sports` 테이블의 종목 번호를 참조하는 \*\*외래 키(Foreign Key)\*\*다. 한 강좌에는 하나의 종목이 연결되고, 한 종목에는 여러 강좌를 개설할 수 있다. 예를 들어 수영 종목에 초급반과 중급반을 둘 수 있다. 이 관계를 **일대다 관계**라고 한다.

#### 강좌 등록하기

```sql
INSERT INTO courses (sports_id, course_name, level, class_days, start_time, capacity, fee)
VALUES (1, '수영 초급 새벽반', '초급', '월수금', '06:00', 20, 70000);
INSERT INTO courses (sports_id, course_name, level, class_days, start_time, capacity, fee)
VALUES (2, '헬스 자유이용', '자유', '매일', '06:00', 50, 50000);

INSERT INTO courses (sports_id, course_name, level, class_days, start_time, capacity, fee)
VALUES (30, '헬스 자유이용', '자유', '매일', '06:00', 50, 50000);
```

수영과 헬스에 각각 `1번`, `2번`이 발급됐다는 전제에서 첫 번째 문장은 **월·수·금 오전 6시, 정원 20명, 수강료 70,000원**인 수영 강좌를 등록한다. 두 번째 문장은 **매일 오전 6시, 정원 50명, 수강료 50,000원**인 헬스 강좌를 등록한다.

세 번째 문장이 참조하는 `30번` 종목이 `sports`에 없다면, PostgreSQL이 외래 키 제약 위반으로 등록을 거부한다.

### 6. 회원과 사물함 연결하기

```sql
-- 1:1 사물함 테이블 생성
CREATE TABLE lockers
(
    locker_no   INT     PRIMARY KEY,
    member_id   INT     NOT NULL UNIQUE REFERENCES members (member_id) ON DELETE CASCADE,
    asign_date  DATE    NOT NULL
);

INSERT INTO lockers VALUES (101, 1, '2026-11-01');
INSERT INTO lockers VALUES (102, 3, '2026-11-01'); -- 임시회원
```

`locker_no`는 사물함 번호를 구분하는 기본 키다. `member_id`에는 다음 규칙이 적용된다.

| 제약 | `lockers`에서 하는 일 |
| --- | --- |
| `NOT NULL` | 배정 행마다 회원 번호를 입력하도록 한다. |
| `REFERENCES members (member_id)` | 등록된 회원에게만 사물함을 배정할 수 있게 한다. |
| `UNIQUE` | 같은 회원 번호가 여러 배정 행에 들어가는 것을 막는다. |
| `ON DELETE CASCADE` | 회원을 삭제하면 그 회원을 참조하는 사물함 배정 행도 함께 삭제한다. |

회원은 사물함 없이 등록할 수 있고, 배정받는 경우에는 최대 하나만 가질 수 있다. 첫 번째 `INSERT`는 **1번 회원에게 101번 사물함**을, 두 번째는 **3번 회원에게 102번 사물함**을 배정하는 구문이다. `-- 임시회원`은 주석이므로, 두 번째 구문이 성공하려면 3번 회원이 실제로 등록돼 있어야 한다. `asign_date`는 수업 원문에 적힌 배정일 컬럼명이다.

### 7. 외래 키 오류의 원인과 확인 방법

공유된 자료에는 터미널 출력이 없어, 아래는 수업 SQL에서 오류가 발생하는 조건과 재실습 때 확인할 방법을 정리했다.

| 실습 구문 | 오류가 발생하는 조건 | 확인과 해결 |
| --- | --- | --- |
| 강좌에 `sports_id = 30` 입력 | `sports`에 30번 종목이 없다. | 등록할 종목의 실제 번호를 조회해 사용하거나 필요한 종목을 먼저 등록한다. |
| 102번 사물함에 `member_id = 3` 입력 | `members`에 3번 회원이 없다. | 임시 회원을 먼저 등록하고 실제 발급된 회원 번호를 확인한다. |
| 같은 회원에게 사물함 추가 배정 | 그 회원 번호가 이미 `lockers`에 있다. | 기존 배정을 조회한다. 배정 변경이 목적이면 기존 배정 행의 수정 여부를 확인한다. |

```txt
SELECT sports_id, sport_name FROM sports ORDER BY sports_id;
SELECT member_id, name FROM members ORDER BY member_id;
SELECT locker_no, member_id, asign_date FROM lockers ORDER BY locker_no;
```

### 8. 회고

지난번에는 Docker 볼륨으로 데이터를 유지하는 방법을 배웠고, 오늘은 그 환경에서 회원관리 DB를 설계하는 데까지 이어졌다. 실습에서 기억할 실행 순서는 **종목을 먼저 등록한 뒤 강좌 등록**, **회원을 먼저 등록한 뒤 사물함 배정**이다. 다시 실습할 때는 자동으로 발급된 번호를 `1`이나 `2`라고 가정하지 않고, `SELECT`나 `INSERT ... RETURNING`으로 확인해야겠다.

다음에는 `JOIN`을 써서 **강좌명 옆에 종목명**, **사물함 번호 옆에 회원 이름**을 표시해 볼 계획이다.

## 03. 검증 및 트러블슈팅

외래 키가 참조하는 부모 행을 먼저 등록하고 실제 발급 ID를 확인해야 한다. 기존 기록의 오류와 수정 흐름을 참고한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] 종목을 만든 뒤 실제 종목 ID를 사용하여 강좌를 등록한다.
- [ ] 존재하지 않는 외래 키와 중복 UNIQUE 값을 테스트 DB에서 입력해 오류를 구분한다.
- [ ] 회원·사물함과 종목·강좌를 JOIN하여 사람 이름과 종목명을 보여 준다.
