# 2026-11-19 TIL | PostgreSQL DML·RETURNING과 Python 연동

## 01. 학습 개요

- **학습일:** 2026-11-19
- **분류:** SQL
- **핵심 키워드:** INSERT, UPDATE, DELETE, RETURNING, psycopg, placeholder
- **한 줄 요약:** DDL 이후 데이터 변경문과 RETURNING을 사용하고 Python에서 PostgreSQL 쿼리를 호출했다.
- [전체 학습 목차](../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1 INSERT와 RETURNING

```txt
INSERT INTO sports (sport_name)
VALUES ('필라테스')
RETURNING *;

SELECT * FROM sports;
```

RETURNING \*는 방금 추가한 행의 모든 컬럼을 반환한다. SERIAL로 발급된 sport\_id와 필라테스라는 종목명을 즉시 확인할 수 있다. 뒤의 SELECT는 종목 전체를 조회한다. 같은 INSERT를 재실행하면 sport\_name에 UNIQUE가 없는 현재 구조에서는 필라테스가 다시 등록될 수 있다.

### 2 조회 결과로 연락 대상 등록

```txt
CREATE TABLE contact_lists
(
    request_id   SERIAL PRIMARY KEY,
    member_id    INT NOT NULL,
    name         VARCHAR(20) NOT NULL,
    reason       VARCHAR(50) NOT NULL,
    request_date DATE NOT NULL
);

SELECT * FROM contact_lists;

TRUNCATE contact_lists;
```

연락 대상 목록에 회원 번호, 이름, 연락 사유, 요청일을 저장한다. member\_id에 외래 키는 지정하지 않았다. members의 이름은 VARCHAR(30)인데 이 테이블은 VARCHAR(20)이므로 20자를 넘는 이름을 복사하면 실패할 수 있다. TRUNCATE는 목록 전체를 비우며 기본적으로 SERIAL 번호를 초기화하지 않는다.

```txt
INSERT INTO contact_lists (member_id, name, reason, request_date)
SELECT member_id, name,
       '이메일 미등록' AS reason,
       CAST('2026-11-19' AS DATE) AS req_date
FROM members
WHERE email IS NULL
UNION
SELECT member_id, name, '휴대폰 미등록', '2026-11-19'::DATE
FROM members
WHERE phone IS NULL
RETURNING *;
```

INSERT INTO ... SELECT는 조회 결과를 등록한다. CAST와 ::DATE는 날짜 형변환 문법이다. 대상 컬럼과 SELECT 결과는 순서대로 연결되므로 req\_date라는 조회 별칭을 써도 request\_date에 들어간다.

UNION은 SELECT 전체 컬럼의 조합이 같은 행을 제거한다. 이메일과 전화번호가 모두 없는 회원은 reason 값이 다르므로 연락 대상에 두 행이 들어간다. 연락 대상 등록 후 이메일을 수정해도 이미 저장한 요청 기록이 자동으로 지워지지는 않는다.

### 3 UPDATE로 회원과 강좌 수정

```txt
SELECT * FROM members WHERE member_id = 2;

UPDATE members
SET email = 'member@example.com'
WHERE member_id = 2
RETURNING *;

SELECT * FROM courses;

UPDATE courses
SET class_days = '월수금', start_time = '20:00'
WHERE course_id = 9
RETURNING course_id, course_name, class_days, start_time;
```

WHERE로 수정 대상을 고르고 SET에서 바꿀 값을 지정한다. 쉼표로 여러 컬럼을 함께 수정할 수 있다. 해당 번호의 행이 존재하면 수정된 이메일이나 강좌 일정이 반환된다. 조건에 맞는 행이 없으면 반환 행도 없다.

```txt
SELECT * FROM courses WHERE sport_id = 1;

UPDATE courses
SET fee = fee * 1.05
WHERE sport_id = 1
RETURNING fee;
```

1번 종목의 수강료를 현재 값에서 5% 인상한다. 예를 들어 기존 70,000원이면 73,500원이다. fee는 INT이므로 계산 결과를 정수로 저장한다. 재실행하면 인상된 값에 다시 1.05를 곱한다.

### 4 서브쿼리로 정원 변경

```txt
UPDATE courses
SET capacity = capacity + 5
WHERE course_id IN (
    SELECT course_id
    FROM enrollments
    WHERE enroll_month = '2026-11'
    GROUP BY course_id
    HAVING COUNT(*) >= 5
)
RETURNING course_id, course_name, capacity;
```

11월 신청이 5건 이상인 강좌를 서브쿼리로 찾고 해당 강좌의 정원을 5명씩 늘린다. 신청 건수에 5를 더하는 동작은 아니다. 현재 조건에는 취소 제외가 없으므로 취소 신청도 집계된다. 재실행하면 정원이 다시 5씩 늘어난다.

수업 원문의 RETURNING course\_id, course\_name capacity는 course\_name에 capacity라는 별칭을 붙이는 문법이다. 정원까지 보려는 의도에 맞춰 위에는 쉼표를 넣어 세 컬럼을 반환하도록 수정했다.

### 5 DELETE와 NOT EXISTS

```txt
SELECT * FROM lockers;

DELETE FROM lockers
WHERE member_id = 38
RETURNING *;
```

38번 회원의 사물함 배정 행을 삭제하고 삭제 전 행을 반환한다. 회원 정보는 members에 별도로 저장돼 있다.

```txt
SELECT m.member_id, m.name, m.join_date
FROM members m
WHERE NOT EXISTS (
    SELECT 1 FROM enrollments e
    WHERE e.member_id = m.member_id
);

DELETE FROM members m
WHERE NOT EXISTS (
    SELECT 1 FROM enrollments e
    WHERE e.member_id = m.member_id
)
RETURNING m.member_id, m.name;
```

NOT EXISTS는 해당 회원의 수강 신청이 한 건도 없을 때 참이다. 먼저 SELECT로 대상을 확인하고 같은 조건의 DELETE를 실행한다. SELECT 1은 존재 여부 검사에 사용하는 상수다. 취소 신청이라도 행이 있으면 삭제 대상에서 제외된다.

lockers.member\_id에 ON DELETE CASCADE가 설정돼 있으므로 회원 삭제 시 연결된 사물함 배정도 삭제된다. contact\_lists.member\_id에는 외래 키가 없어 연락 요청 기록은 남는다.

### 6 DELETE TRUNCATE DROP TABLE 비교

| 구문 | 삭제 대상 | WHERE | 테이블 구조 | 자동 번호 기본 동작 |
| --- | --- | --- | --- | --- |
| DELETE FROM 테이블 | 조건에 맞는 행 또는 전체 행 | 사용 가능 | 유지 | 유지 |
| TRUNCATE 테이블 | 전체 행 | 사용 불가 | 유지 | 유지 |
| DROP TABLE 테이블 | 테이블 객체와 데이터 | 사용 불가 | 삭제 | 소유된 SERIAL 시퀀스도 삭제 |

```txt
-- 전체 목록을 비우고 번호도 초기화할 때 사용하는 별도 예시
TRUNCATE contact_lists RESTART IDENTITY;
```

PostgreSQL에서는 위 세 작업 모두 트랜잭션 안에서 실행하고 COMMIT하기 전이라면 ROLLBACK으로 되돌릴 수 있다. 외래 키가 연결된 테이블은 삭제 방식별 제약을 확인해야 한다.

### 7 맥에서 Python 프로젝트 열기

```txt
cd ..
ls
mkdir sportscenter_app
cd sportscenter_app
code .
```

SportsCenter에서 상위 02\_database로 이동해 폴더 목록을 확인한 뒤 sportscenter\_app을 만들었다. code .은 현재 폴더를 VS Code에서 연다. Python 가상환경 생성과 의존성 설치 명령은 이번 터미널 기록에 없으므로 실제 실행 과정으로 추가하지 않았다.

### 8 Psycopg 연결과 강좌 조회

```txt
import psycopg
from psycopg.rows import dict_row

# 공개 문서에서는 비밀번호를 예시 값으로 표시
DSN = "host=localhost port=5432 dbname=sportscenter user=postgres password=YOUR_PASSWORD"
MONTH = "2026-11"

LIST_SQL = """
SELECT DISTINCT c.course_id, s.sport_name,
       c.course_name, c.class_days, c.fee
FROM courses c
JOIN sports s ON c.sport_id = s.sport_id
LEFT JOIN enrollments e
    ON c.course_id = e.course_id
   AND e.enroll_month = %s
ORDER BY c.course_id
"""

def list_courses(conn):
    for c in conn.execute(LIST_SQL, (MONTH,)):
        print(
            f"{c['course_id']:>3} | {c['sport_name']} | "
            f"{c['course_name']} | {c['class_days']} | {c['fee']}원"
        )
```

DSN은 접속할 호스트, 포트, DB, 사용자와 비밀번호를 담는다. dict\_row를 쓰면 행을 c\['course\_name'\]처럼 컬럼명으로 읽을 수 있다. :>3은 강좌 번호를 폭 3칸에 오른쪽 정렬하는 출력 서식이다.

%s는 SQL 값의 자리표시자다. 실제 값은 execute의 두 번째 인자로 전달한다. (MONTH,)는 요소가 하나인 튜플이며 쉼표가 필요하다. %S는 대문자라 지원되지 않는다. 자리표시자에 직접 따옴표를 붙이거나 문자열 보간으로 값을 끼워 넣지 않는다.

현재 LEFT JOIN은 신청 행이 없어도 강좌를 유지한다. e의 값을 출력하거나 WHERE에서 검사하지 않아 이 쿼리는 11월 신청 가능 여부나 잔여 정원을 판정하지 않는다. DISTINCT는 신청 행 연결로 중복된 강좌 표시를 제거한다.

### 9 수강 신청 코드 점검과 보완

수업 원문에서 확인한 부분은 다음과 같다.

- VALUES 안에 git이 섞여 있어 SQL 구문 오류가 발생한다.
- fee = 0은 수강료 조회 TODO 상태라 0원이 저장될 수 있다.
- MEMBER\_ID와 COURSE\_ID는 고정값이며 사용자 입력은 TODO 상태다.
- 같은 회원·강좌·월이 이미 등록돼 있으면 enrollments의 복합 기본 키 중복 오류가 발생한다.

아래는 git을 제거하고 실제 강좌 수강료를 조회하도록 보완한 학습용 코드다. 회원과 강좌 번호는 수업처럼 고정값을 유지했다.

```txt
MEMBER_ID = 10
COURSE_ID = 1

def enroll(conn, member_id, course_id):
    course = conn.execute(
        "SELECT fee FROM courses WHERE course_id = %s",
        (course_id,),
    ).fetchone()

    if course is None:
        raise ValueError(f"존재하지 않는 강좌 번호입니다: {course_id}")

    conn.execute(
        "INSERT INTO enrollments "
        "(member_id, course_id, enroll_month, status, pay_amount) "
        "VALUES (%s, %s, %s, '수강중', %s)",
        (member_id, course_id, MONTH, course['fee']),
    )

def main():
    with psycopg.connect(DSN, row_factory=dict_row) as conn:
        list_courses(conn)
        enroll(conn, MEMBER_ID, COURSE_ID)
    print("수강신청 완료되었습니다.")

if __name__ == "__main__":
    main()
```

이 코드와 앞 절의 import, DSN, MONTH, LIST\_SQL, list\_courses를 같은 Python 파일에 둔다. with 블록이 정상 종료되면 커밋하고 연결을 닫는다. 예외로 빠져나가면 롤백한다. 완료 문구는 커밋이 끝난 뒤에 출력하도록 옮겼다.

기존 신청 중복, 없는 회원 번호, 정원 초과는 확인할 항목이다. 이 보완 예제에는 정원 확인과 동시 신청 제어를 구현하지 않았다. 기존 신청과 겹치면 DB가 중복을 거부하며 with 블록을 벗어나 롤백된다. 실제 접속 실행과 성공 출력은 미검증 상태다.

#### 재실습 확인 순서

1. 강좌 목록 조회가 되는지 확인한다.
2. 신청할 회원과 강좌가 존재하고 같은 달 신청이 없는지 확인한다.
3. 프로그램을 한 번 실행한 후 아래 쿼리로 신청 금액과 상태를 확인한다.

```txt
SELECT member_id, course_id, enroll_month, status, pay_amount
FROM enrollments
WHERE member_id = 10
  AND course_id = 1
  AND enroll_month = '2026-11';
```

### 10 오류와 회고

SQL 변경문에는 WHERE와 RETURNING을 함께 사용해 대상과 결과를 확인하는 습관이 필요하다. course\_name capacity처럼 쉼표가 빠져도 별칭으로 해석돼 오류 없이 다른 결과가 나올 수 있었다. Python에서는 자리표시자의 대소문자, 튜플의 쉼표, SQL 문자열 사이 공백을 확인해야 한다.

## 03. 검증 및 트러블슈팅

자리표시자는 %s를 사용하며 SQL 문자열 공백, 쉼표와 WHERE 조건을 확인한다. 변경 쿼리는 테스트 DB에서 실행한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] UPDATE 대상 행을 SELECT로 먼저 확인하고 RETURNING으로 변경 결과를 확인한다.
- [ ] DELETE, TRUNCATE, DROP TABLE의 대상과 영향을 비교한다.
- [ ] psycopg 쿼리의 값 파라미터를 문자열 조립과 구분하고 commit이 필요한 시점을 설명한다.
