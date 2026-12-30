# 2026-11-18 TIL | PostgreSQL 집계·JOIN·서브쿼리

## 01. 학습 개요

- **학습일:** 2026-11-18
- **분류:** SQL
- **핵심 키워드:** AND/OR, CASE, COUNT, GROUP BY, HAVING, JOIN, subquery
- **한 줄 요약:** 조건과 정렬부터 집계·조인·서브쿼리까지 학습하며 회원과 강좌 데이터를 분석했다.
- [전체 학습 목차](../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

### 1 AND와 OR로 조건 묶기

```sql
SELECT course_name, level, start_time
FROM courses
WHERE sport_id = 1 AND (level = '초급' OR start_time < '9:00');
```

수영 종목 중 초급이거나 오전 9시 이전에 시작하는 강좌를 찾는다. 괄호 안 OR를 먼저 묶는다. PostgreSQL에서는 TIME과 비교하므로 9:00은 오전 9시다.

#### 시드 기준 재계산 결과

| course\_name | level | start\_time |
| --- | --- | --- |
| 수영 초급 새벽반 | 초급 | 06:00 |
| 아쿠아로빅 | 초급 | 10:00 |
| 수영 마스터즈반 | 상급 | 07:00 |

총 3행

### 2 CASE로 요금 구분하기

```sql
SELECT name, birth_year, CASE WHEN birth_year <= 1960 THEN '할인' WHEN birth_year >= 2000 THEN '청소년' ELSE '일반' END AS 요금구분
FROM members
ORDER BY birth_year, name
LIMIT 10;
```

위에서부터 처음 참인 WHEN을 적용한다. 1960년과 2000년을 포함한다. 청소년이라는 이름은 수업에서 정한 출생연도 분류이며 실제 나이 기준은 별도로 정해야 한다.

#### 시드 기준 재계산 결과

| name | birth\_year | 요금구분 |
| --- | --- | --- |
| 권서현 | 1955 | 할인 |
| 황다은 | 1955 | 할인 |
| 권준서 | 1958 | 할인 |
| 장성민 | 1959 | 할인 |
| 장채원 | 1959 | 할인 |
| 서예린 | 1960 | 할인 |
| 신민재 | 1960 | 할인 |
| 정유진 | 1960 | 할인 |
| 신지아 | 1962 | 일반 |
| 황은지 | 1962 | 일반 |

총 10행

### 3 수강료 내림차순 정렬

```sql
SELECT course_name, fee
FROM courses
WHERE fee >= 80000
ORDER BY fee DESC, course_name;
```

8만 원 이상인 강좌를 비싼 순으로 정렬하고 금액이 같으면 강좌명으로 정렬한다.

#### 시드 기준 재계산 결과

| course\_name | fee |
| --- | --- |
| 헬스 PT 그룹반 | 150000 |
| 골프 중급반 | 130000 |
| 골프 입문반 | 120000 |
| 골프 타석 자유이용 | 90000 |
| 수영 마스터즈반 | 90000 |
| 수영 상급 저녁반 | 80000 |

총 6행

### 4 이메일 정렬과 NULL

```sql
SELECT name, email
FROM members
ORDER BY email DESC, name;
```

PostgreSQL에서 DESC의 기본 NULL 배치는 NULLS FIRST다. 이메일 미기재 회원이 먼저 온다. 마지막에 두려면 email DESC NULLS LAST를 쓴다.

#### 시드 기준 재계산 결과

총 60행

### 5 강좌 전체 집계

```sql
SELECT COUNT(*) AS 강좌수, MIN(fee) AS 최저수강료, MAX(fee) AS 최고수강료, SUM(capacity) AS 전체정원, ROUND(AVG(fee), 2) AS 평균수강료
FROM courses;
```

COUNT는 행 수, MIN과 MAX는 최솟값과 최댓값, SUM은 합계, AVG는 평균이다. ROUND로 평균 소수점 둘째 자리까지 표현한다.

#### 시드 기준 재계산 결과

| 강좌수 | 최저수강료 | 최고수강료 | 전체정원 | 평균수강료 |
| --- | --- | --- | --- | --- |
| 14 | 40000 | 150000 | 266 | 81785.71 |

총 1행

### 6 COUNT 별표와 컬럼의 차이

```sql
SELECT COUNT(*) AS 회원수, COUNT(email) AS 이메일있음, COUNT(phone) AS 전화번호있음, COUNT(DISTINCT region) AS 거주지
FROM members;
```

COUNT(\*)는 모든 행을 센다. COUNT(컬럼)은 NULL을 제외한다. COUNT(DISTINCT region)은 NULL을 제외한 서로 다른 지역 수다.

#### 시드 기준 재계산 결과

| 회원수 | 이메일있음 | 전화번호있음 | 거주지 |
| --- | --- | --- | --- |
| 60 | 45 | 57 | 5 |

총 1행

### 7 11월 신청과 금액 집계

```sql
SELECT COUNT(*) AS 신청건수, SUM(pay_amount) AS 매출, MAX(pay_amount) AS 최고매출
FROM enrollments
WHERE enroll_month = '2026-11';
```

MAX는 신청 한 건의 최대 금액이다. 이 쿼리는 취소 상태도 포함한다. 별칭 매출은 입력된 pay\_amount 합계이며 환불이나 취소 제외 규칙은 반영하지 않았다.

#### 시드 기준 재계산 결과

| 신청건수 | 매출 | 최고매출 |
| --- | --- | --- |
| 56 | 4286500 | 150000 |

총 1행

### 8 월별 GROUP BY

```sql
SELECT enroll_month AS 신청월, COUNT(*) AS 신청건수, SUM(pay_amount) AS 매출
FROM enrollments
GROUP BY enroll_month
ORDER BY enroll_month;
```

월별로 행을 묶어서 신청 건수와 납부 금액 합계를 계산한다.

#### 시드 기준 재계산 결과

| 신청월 | 신청건수 | 매출 |
| --- | --- | --- |
| 2026-08 | 46 | 3123500 |
| 2026-09 | 48 | 3117000 |
| 2026-10 | 50 | 3376500 |
| 2026-11 | 56 | 4286500 |

총 4행

### 9 월과 상태로 함께 묶기

```sql
SELECT enroll_month, status, COUNT(*) AS 건수
FROM enrollments
GROUP BY enroll_month, status
ORDER BY enroll_month, status;
```

월과 상태의 조합마다 한 행을 만든다.

#### 시드 기준 재계산 결과

| enroll\_month | status | 건수 |
| --- | --- | --- |
| 2026-08 | 수료 | 42 |
| 2026-08 | 취소 | 4 |
| 2026-09 | 수료 | 43 |
| 2026-09 | 취소 | 5 |
| 2026-10 | 수료 | 47 |
| 2026-10 | 취소 | 3 |
| 2026-11 | 수강중 | 56 |

총 7행

### 10 WHERE와 HAVING

```sql
SELECT course_id, COUNT(*) AS 누적신청
FROM enrollments
WHERE status <> '취소'
GROUP BY course_id
HAVING COUNT(*) >= 18
ORDER BY 누적신청 DESC, course_id;
```

WHERE로 취소 행을 제외하고 강좌별 집계를 한 다음 HAVING으로 누적 신청이 18건 이상인 그룹을 남긴다. 여러 달 신청을 합산하므로 고유 회원 수와는 다르다.

#### 시드 기준 재계산 결과

| course\_id | 누적신청 |
| --- | --- |
| 13 | 23 |
| 8 | 21 |
| 11 | 18 |

총 3행

### 11 지역별 회원 수 필터

```sql
SELECT region, COUNT(*) AS 회원수
FROM members
GROUP BY region
HAVING COUNT(*) >= 10
ORDER BY 회원수 DESC;
```

지역별 회원이 10명 이상인 그룹만 남긴다. 동률 지역의 표시 순서는 지정하지 않았다.

#### 시드 기준 재계산 결과

| region | 회원수 |
| --- | --- |
| 서대문구 | 22 |
| 마포구 | 17 |
| 은평구 | 10 |

총 3행

### 12 UNION으로 월별 명단 합치기

```sql
SELECT member_id
FROM enrollments
WHERE course_id = 4 AND enroll_month = '2026-09'
UNION SELECT member_id
FROM enrollments
WHERE course_id = 4 AND enroll_month = '2026-10'
UNION SELECT member_id
FROM enrollments
WHERE course_id = 4 AND enroll_month = '2026-11'
ORDER BY member_id;
```

세 달의 4번 강좌 신청 명단을 합치고 같은 회원 번호의 중복을 제거한다. 취소 상태 제외 조건은 없다.

#### 시드 기준 재계산 결과

member\_id

---

10

---

11

---

18

---

37

---

46

---

총 5행

### 13 UNION ALL로 연락처 합치기

```sql
SELECT '강사' AS 구분, name, phone
FROM instructors
WHERE sport_id = 4
UNION ALL SELECT '회원' AS 구분, name, phone
FROM members
WHERE region = '영등포구';
```

두 결과를 중복 제거 없이 합친다. 각 SELECT의 열 개수와 대응하는 자료형이 호환되어야 한다. ORDER BY가 없으므로 행 순서는 보장되지 않는다.

#### 시드 기준 재계산 결과

| 구분 | name | phone |
| --- | --- | --- |
| 강사 | 강사 A | 010-0000-0000 |
| 강사 | 차예린 | NULL |
| 회원 | 회원 A | 010-0000-0000 |
| 회원 | 회원 B | 010-0000-0000 |
| 회원 | 회원 C | 010-0000-0000 |
| 회원 | 회원 D | 010-0000-0000 |

총 6행

### 14 수강 신청에 회원과 강좌 연결

```sql
SELECT e.member_id, m.name, c.course_name, e.enroll_month, e.status
FROM enrollments e
LEFT JOIN members m ON e.member_id = m.member_id
LEFT JOIN courses c ON e.course_id = c.course_id
WHERE e.course_id = 6 AND e.enroll_month = '2026-11'
ORDER BY m.name;
```

e, m, c는 테이블 별칭이다. 신청 행을 기준으로 회원명과 강좌명을 붙여 11월 6번 강좌 명단을 조회한다.

#### 시드 기준 재계산 결과

| member\_id | name | course\_name | enroll\_month | status |
| --- | --- | --- | --- | --- |
| 50 | 류우진 | 헬스 PT 그룹반 | 2026-11 | 수강중 |
| 11 | 류은찬 | 헬스 PT 그룹반 | 2026-11 | 수강중 |
| 52 | 신민재 | 헬스 PT 그룹반 | 2026-11 | 수강중 |
| 21 | 신우진 | 헬스 PT 그룹반 | 2026-11 | 수강중 |

총 4행

### 15 LEFT JOIN으로 미배정 강좌 포함

```sql
SELECT c.course_id, c.course_name, i.name AS 강사
FROM courses c
LEFT JOIN instructors i ON c.instructor_id = i.instructor_id
ORDER BY c.course_id;
```

왼쪽 courses의 모든 강좌를 유지한다. 담당 강사가 없는 강좌는 강사 칸이 NULL이다.

#### 시드 기준 재계산 결과

| course\_id | course\_name | 강사 |
| --- | --- | --- |
| 1 | 수영 초급 새벽반 | 한지수 |
| 2 | 헬스 자유이용 | NULL |
| 3 | 수영 중급 저녁반 | 오민재 |
| 4 | 수영 상급 저녁반 | 오민재 |
| 5 | 아쿠아로빅 | 한지수 |
| 6 | 헬스 PT 그룹반 | 윤서연 |
| 7 | 근력운동 입문반 | 강태호 |
| 8 | 골프 입문반 | 임도현 |
| 9 | 골프 중급반 | 서하늘 |
| 10 | 골프 타석 자유이용 | NULL |
| 11 | 라틴댄스 초급 | 강사 A |
| 12 | 볼룸댄스 중급 | 강사 A |
| 13 | 실버 스포츠댄스 | 강사 A |
| 14 | 수영 마스터즈반 | 한지수 |

총 14행

### 16 FULL OUTER JOIN으로 양쪽 전체 포함

```sql
SELECT c.course_id, c.course_name, i.name AS 강사
FROM courses c
FULL OUTER JOIN instructors i ON c.instructor_id = i.instructor_id
ORDER BY c.course_id;
```

담당 강사가 없는 강좌와 담당 강좌가 없는 강사를 모두 포함한다. PostgreSQL ASC 기본값에 따라 course\_id가 NULL인 강사는 뒤에 온다. 그 강사들 사이의 순서는 지정하지 않았다.

#### 시드 기준 재계산 결과

| course\_id | course\_name | 강사 |
| --- | --- | --- |
| 1 | 수영 초급 새벽반 | 한지수 |
| 2 | 헬스 자유이용 | NULL |
| 3 | 수영 중급 저녁반 | 오민재 |
| 4 | 수영 상급 저녁반 | 오민재 |
| 5 | 아쿠아로빅 | 한지수 |
| 6 | 헬스 PT 그룹반 | 윤서연 |
| 7 | 근력운동 입문반 | 강태호 |
| 8 | 골프 입문반 | 임도현 |
| 9 | 골프 중급반 | 서하늘 |
| 10 | 골프 타석 자유이용 | NULL |
| 11 | 라틴댄스 초급 | 강사 A |
| 12 | 볼룸댄스 중급 | 강사 A |
| 13 | 실버 스포츠댄스 | 강사 A |
| 14 | 수영 마스터즈반 | 한지수 |
| NULL | NULL | 차예린 |

총 15행

### 17 전체 평균 수강료

```sql
SELECT AVG(fee)
FROM courses;
```

스칼라 서브쿼리에 사용할 전체 강좌 평균이다. 결과에는 소수 자릿수를 읽기 쉽게 표시했다.

#### 시드 기준 재계산 결과

AVG(fee)

---

81785.7142857143

---

총 1행

### 18 WHERE의 스칼라 서브쿼리

```sql
SELECT course_name, fee
FROM courses
WHERE fee > (SELECT AVG(fee)
FROM courses)
ORDER BY fee DESC, course_name;
```

서브쿼리에서 평균 한 값을 구하고 그 값보다 비싼 강좌만 찾는다.

#### 시드 기준 재계산 결과

| course\_name | fee |
| --- | --- |
| 헬스 PT 그룹반 | 150000 |
| 골프 중급반 | 130000 |
| 골프 입문반 | 120000 |
| 골프 타석 자유이용 | 90000 |
| 수영 마스터즈반 | 90000 |

총 5행

### 19 FROM의 서브쿼리

```sql
SELECT member_id, total_paid
FROM ( SELECT member_id, SUM(pay_amount) AS total_paid
FROM enrollments
GROUP BY member_id ) AS paid
WHERE total_paid >= 400000
ORDER BY total_paid DESC, member_id;
```

회원별 납부 합계를 paid라는 임시 조회 결과로 만든 뒤 합계가 40만 원 이상인 회원을 찾는다.

#### 시드 기준 재계산 결과

| member\_id | total\_paid |
| --- | --- |
| 21 | 670000 |
| 42 | 630000 |
| 9 | 480000 |
| 28 | 480000 |
| 54 | 480000 |
| 11 | 470000 |
| 50 | 450000 |
| 8 | 445000 |

총 8행

### 20 인라인 뷰에 회원 이름 연결

```sql
SELECT paid.member_id AS 회원번호, m.name AS 회원명, paid.total_paid AS 매출액
FROM ( SELECT member_id, SUM(pay_amount) AS total_paid
FROM enrollments
GROUP BY member_id ) AS paid
LEFT JOIN members m ON paid.member_id = m.member_id
WHERE total_paid >= 400000
ORDER BY paid.total_paid DESC, paid.member_id;
```

FROM의 서브쿼리를 인라인 뷰라고 부른다. 집계 결과에 회원 테이블을 연결해 이름을 함께 표시한다. CREATE VIEW로 저장된 객체를 만드는 구문과 구별된다.

#### 시드 기준 재계산 결과

| 회원번호 | 회원명 | 매출액 |
| --- | --- | --- |
| 21 | 신우진 | 670000 |
| 42 | 강나연 | 630000 |
| 9 | 김정우 | 480000 |
| 28 | 조동현 | 480000 |
| 54 | 조지아 | 480000 |
| 11 | 류은찬 | 470000 |
| 50 | 류우진 | 450000 |
| 8 | 윤동현 | 445000 |

총 8행

### 21 SELECT의 스칼라 서브쿼리

```sql
SELECT course_name, fee, ROUND((SELECT AVG(fee)
FROM courses), 2) AS 전체평균, fee - ROUND((SELECT AVG(fee)
FROM courses), 2) AS 평균과차이
FROM courses;
```

각 강좌에 전체 평균과 차이를 붙인다. 차이가 양수면 평균보다 비싸다. 여기서는 평균을 먼저 반올림한 뒤 차이를 계산한다.

#### 시드 기준 재계산 결과

| course\_name | fee | 전체평균 | 평균과차이 |
| --- | --- | --- | --- |
| 수영 초급 새벽반 | 70000 | 81785.71 | -11785.71 |
| 헬스 자유이용 | 50000 | 81785.71 | -31785.71 |
| 수영 중급 저녁반 | 75000 | 81785.71 | -6785.71 |
| 수영 상급 저녁반 | 80000 | 81785.71 | -1785.71 |
| 아쿠아로빅 | 65000 | 81785.71 | -16785.71 |
| 헬스 PT 그룹반 | 150000 | 81785.71 | 68214.29 |
| 근력운동 입문반 | 60000 | 81785.71 | -21785.71 |
| 골프 입문반 | 120000 | 81785.71 | 38214.29 |
| 골프 중급반 | 130000 | 81785.71 | 48214.29 |
| 골프 타석 자유이용 | 90000 | 81785.71 | 8214.29 |
| 라틴댄스 초급 | 60000 | 81785.71 | -21785.71 |
| 볼룸댄스 중급 | 65000 | 81785.71 | -16785.71 |
| 실버 스포츠댄스 | 40000 | 81785.71 | -41785.71 |
| 수영 마스터즈반 | 90000 | 81785.71 | 8214.29 |

총 14행

### 22 실행 시간 확인

```txt
\timing on
```

psql에서 실행 시간 표시를 켠다. 활성화 안내는 언어 설정에 따라 다르며 이후 쿼리마다 실제 소요 시간이 표시된다. 실행 시간은 장비와 상태마다 달라 숫자를 임의로 넣지 않았다.

### 수업 중 오류와 수정

JOIN 조회에서 c.course\_name 다음 쉼표가 빠져 e.enroll\_month 부근에 구문 오류가 났다. 컬럼 사이 쉼표를 추가하고 courser를 courses로 고쳤다. 서브쿼리에서는 SUM의 별칭을 total\_amount로 적고 바깥에서 total\_paid를 사용해 컬럼 없음 오류가 났다. 오늘 정리한 쿼리는 안팎 모두 total\_paid로 통일했다. 수정 후 PostgreSQL에서의 재실행 성공 여부는 별도로 확인해야 한다.

## 03. 검증 및 트러블슈팅

JOIN의 쉼표 누락, 테이블명 오타, 서브쿼리 별칭 불일치를 수정하는 내용이 원문에 있다. 수정 쿼리의 실제 DB 재실행은 별도 확인 사항이다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] WHERE와 HAVING이 적용되는 시점을 예제로 비교한다.
- [ ] COUNT(*)와 COUNT(컬럼)의 NULL 처리 차이를 설명한다.
- [ ] INNER JOIN과 LEFT JOIN에서 매칭되지 않는 행이 남는지 확인한다.
