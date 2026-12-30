# 2026-11-13 TIL | Docker와 PostgreSQL CLI·데이터 보존

## 01. 학습 개요

- **학습일:** 2026-11-13
- **분류:** Docker
- **핵심 키워드:** PostgreSQL, psql, docker cp, exec, volume, Compose
- **한 줄 요약:** Docker로 PostgreSQL을 실행하고 psql·SQL 파일·볼륨을 관리하는 방법을 학습했다.
- [전체 학습 목차](../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

---

### PART 1. PostgreSQL 기본 개념

#### 1. 오늘의 학습 목표

- [ ] PostgreSQL 컨테이너 실행하기

- [ ] psql에서 데이터베이스 생성하기

- [ ] 테이블과 데이터를 SQL로 관리하기

- [ ] Docker CLI 명령어 역할 구분하기

- [ ] SQL 파일을 컨테이너에서 실행하기

- [ ] Docker Volume으로 데이터 유지하기

- [ ] Docker Compose 설정 파일 이해하기

#### 2. PostgreSQL과 MySQL 비교

두 프로그램은 모두 관계형 데이터베이스 관리 시스템이다.

| 구분 | MySQL | PostgreSQL |
| --- | --- | --- |
| 이미지 | mysql:8.4 | postgres:18 |
| 기본 포트 | 3306 | 5432 |
| 관리자 계정 | root | postgres |
| CLI | mysql | psql |
| DB 목록 | SHOW DATABASES; | \\l |
| DB 선택 | USE 이름; | \\c 이름 |

**기억할 점**

PostgreSQL 컨테이너에 접속할 때는 `mysql`이 아니라 `psql`을 사용한다.

#### 3. 이미지와 컨테이너

```txt
docker pull postgres:18
```

이미지를 다운로드한다.

```txt
docker run -d \
  --name my-pg \
  -e POSTGRES_PASSWORD=YOUR_PASSWORD \
  -p 5432:5432 \
  postgres:18
```

해당 이미지를 바탕으로 PostgreSQL 컨테이너를 생성한다.

##### 옵션 설명

- `d`: 백그라운드 실행
- `-name`: 컨테이너 이름
- `e`: 환경 변수
- `p`: 포트 연결

##### 환경 변수

`POSTGRES_PASSWORD`는 초기 비밀번호를 설정한다.

`POSTGRES_USER`는 초기 사용자 이름을 지정할 수 있다.

`POSTGRES_DB`는 초기 데이터베이스 이름을 지정할 수 있다.

기존 데이터가 있는 볼륨을 사용하면 초기화 환경 변수는 다시 적용되지 않을 수 있다.

#### 4. psql 접속과 기본 명령어

```txt
docker exec -it my-pg psql -U postgres
```

PostgreSQL에 접속한다.

접속 후 자주 사용하는 명령어:

| 명령어 | 의미 |
| --- | --- |
| `\l` | 데이터베이스 목록 |
| `\c 이름` | 데이터베이스 연결 |
| `\dt` | 테이블 목록 |
| `\d 이름` | 테이블 구조 |
| `\conninfo` | 현재 연결 정보 |
| `\q` | psql 종료 |

---

### PART 2. SQL 실습

#### 5. 데이터베이스 생성과 전환

```txt
CREATE DATABASE kant_shop;
```

데이터베이스를 생성한다.

```txt
\l
\c kant_shop
```

생성한 데이터베이스 목록을 확인하고 연결한다.

##### 왜 데이터베이스를 따로 만들까?

프로젝트별로 데이터를 구분하여 관리하기 위해서다.

#### 6. 테이블 생성

```txt
CREATE TABLE product (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price INTEGER NOT NULL,
    stock INTEGER NOT NULL
);
```

##### 핵심 문법

- `SERIAL`: 자동 증가 값에 활용
- `PRIMARY KEY`: 기본 키
- `VARCHAR`: 문자열
- `INTEGER`: 정수
- `NOT NULL`: NULL 허용 안 함

테이블 목록:

```txt
\dt
```

테이블 구조:

```txt
\d product
```

#### 7. INSERT, SELECT, DROP

##### 데이터 추가

```txt
INSERT INTO product (name, price, stock)
VALUES ('무선 이어폰', 35000, 100);
```

##### 데이터 조회

```txt
SELECT * FROM product;
```

##### 조건 조회

```txt
SELECT * FROM product WHERE stock > 0;
```

##### 테이블 삭제

```txt
DROP TABLE product;
```

##### 주의할 점

`DROP`은 테이블이나 데이터베이스 자체를 삭제하는 명령어다.

삭제 전에 필요한 데이터인지 확인해야 한다.

#### 8. SQL과 psql 명령어 차이

**SQL**

```txt
CREATE DATABASE kant_shop;
SELECT * FROM product;
```

일반적으로 세미콜론으로 문장을 끝낸다.

**psql 전용 명령**

```txt
\l
\c kant_shop
\dt
```

백슬래시로 시작하며 일반 SQL과 사용 방식이 다르다.

##### 자주 헷갈리는 부분

SQL 문장에 세미콜론을 빠뜨리면 psql이 입력을 계속 기다릴 수 있다.

입력 중인 SQL을 취소하려면 `\r`을 사용할 수 있다.

---

### PART 3. Docker CLI

#### 9. Docker 명령어 읽는 방법

예시:

```txt
docker run -d --name my-pg postgres:18
```

명령어를 다음과 같이 구분해서 읽는다.

| 구성 | 의미 |
| --- | --- |
| docker | Docker CLI |
| run | 수행할 작업 |
| -d | 옵션 |
| --name my-pg | 이름 지정 |
| postgres:18 | 사용할 이미지 |

##### 여러 줄 명령

```txt
docker run -d \
  --name my-pg \
  -e POSTGRES_PASSWORD=YOUR_PASSWORD \
  postgres:18
```

macOS의 셸에서는 줄 끝의 `\`를 이용해 명령을 이어서 작성할 수 있다.

**주의:** 백슬래시 뒤에 공백이 있으면 명령이 제대로 이어지지 않을 수 있다.

#### 10. 컨테이너 관리

```txt
docker ps
docker ps -a
docker stop my-pg
docker start my-pg
docker restart my-pg
docker logs my-pg
```

##### 헷갈리기 쉬운 명령어

**run vs start**

- `run`: 새로운 컨테이너 생성
- `start`: 기존 컨테이너 실행

**stop vs rm**

- `stop`: 정지
- `rm`: 삭제

**images vs ps**

- `images`: 이미지 조회
- `ps`: 컨테이너 조회

#### 11. docker cp

로컬 파일을 컨테이너 내부로 복사할 때 사용한다.

```txt
docker cp kant_shop.sql my-pg:/tmp/kant_shop.sql
```

##### 코드 해석

`kant_shop.sql`: 내 컴퓨터의 파일

`my-pg`: 컨테이너 이름

`/tmp/kant_shop.sql`: 컨테이너 내부 저장 위치

##### 확인

```txt
docker exec my-pg ls /tmp
```

#### 12. docker exec 세 가지 활용

##### 방법 1. bash 접속

```txt
docker exec -it my-pg bash
```

컨테이너 내부 셸에서 여러 명령을 실행한다.

##### 방법 2. 명령 한 번 실행

```txt
docker exec my-pg ls /tmp
```

컨테이너 안에 직접 들어가지 않고 한 명령만 실행한다.

##### 방법 3. psql 바로 접속

```txt
docker exec -it my-pg psql -U postgres
```

PostgreSQL 클라이언트를 바로 실행한다.

#### 13. SQL 파일 실행 두 가지 방법

##### A. 파일 복사 후 실행

```txt
docker cp kant_shop.sql my-pg:/tmp/kant_shop.sql

docker exec -it my-pg \
  psql -U postgres -f /tmp/kant_shop.sql
```

##### B. 로컬 파일 바로 전달

```txt
docker exec -i my-pg \
  psql -U postgres < kant_shop.sql
```

##### 차이

A는 SQL 파일을 컨테이너에 복사한다.

B는 파일 내용을 컨테이너의 표준 입력으로 전달한다.

`<`를 사용한 경우에는 `-i`가 중요하다.

---

### PART 4. Volume과 Compose

#### 14. Docker Volume

볼륨은 컨테이너의 데이터를 별도로 저장하는 공간이다.

##### 생성

```txt
docker volume create pgdata
```

##### 목록

```txt
docker volume ls
```

##### 상세 조회

```txt
docker volume inspect pgdata
```

##### 왜 사용할까?

컨테이너를 삭제하고 다시 생성하더라도 데이터를 보존하기 위해서다.

#### 15. PostgreSQL 18 볼륨 경로

```txt
-v pgdata:/var/lib/postgresql
```

PostgreSQL 18 이미지에서는 `/var/lib/postgresql`에 볼륨을 연결한다.

이전 버전과 저장 경로가 다를 수 있으므로 버전에 맞는 경로를 사용해야 한다.

##### 중요한 주의사항

볼륨에 기존 데이터가 있으면 새로운 `POSTGRES_PASSWORD` 설정이 기존 비밀번호를 자동으로 바꾸지 않는다.

볼륨을 삭제하면 저장된 데이터도 사라지므로 주의해야 한다.

#### 16. compose.yaml

Docker Compose는 여러 실행 옵션을 YAML 파일로 관리한다.

```txt
services:
  db:
    image: postgres:18
    container_name: my-pg
    environment:
      POSTGRES_PASSWORD: "YOUR_PASSWORD"
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql

volumes:
  pgdata:
```

##### YAML 규칙

- 들여쓰기는 공백
- 같은 수준의 항목은 동일한 들여쓰기
- `key: value` 구조
- 목록은  사용

#### 17. Docker Compose 명령

```txt
docker compose config
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

##### 각각의 역할

- `config`: 설정 확인
- `up -d`: 실행
- `ps`: 상태 확인
- `logs`: 로그
- `down`: 컨테이너와 네트워크 정리

##### compose exec

```txt
docker compose exec db psql -U postgres
```

`docker exec`에는 컨테이너 이름을, `docker compose exec`에는 서비스 이름을 사용한다.

---

### PART 5. 오류 분석과 복습

#### 18. 자주 발생하는 오류

| 오류 상황 | 가능한 원인 | 확인·해결 |
| --- | --- | --- |
| 비밀번호 인증 실패 | 잘못된 비밀번호 | 초기화 설정과 기존 볼륨 확인 |
| 포트 충돌 | 5432 이미 사용 중 | 다른 호스트 포트 사용 |
| DB가 존재함 | 같은 DB 중복 생성 | `\l`로 목록 확인 |
| SQL 명령이 끝나지 않음 | 세미콜론 누락 | `;` 또는 `\r` |
| 컨테이너를 찾지 못함 | 이름 착오 | `docker ps -a` |
| YAML 오류 | 들여쓰기 문제 | `docker compose config` |
| 볼륨 삭제 실패 | 사용 중인 컨테이너 존재 | 연결 컨테이너 확인 |

이 오류들은 강의에서 다룬 대표 사례이며, 실제 개인 실습에서 발생했는지는 별도로 기록해야 한다.

#### 19. Docker 명령어 치트시트

| 명령어 | 기억할 역할 |
| --- | --- |
| `pull` | 이미지 다운로드 |
| `images` | 이미지 확인 |
| `run` | 새 컨테이너 생성 |
| `ps -a` | 전체 컨테이너 확인 |
| `stop` | 정지 |
| `start` | 재시작 |
| `exec` | 내부 명령 실행 |
| `cp` | 파일 복사 |
| `logs` | 로그 확인 |
| `volume create` | 볼륨 생성 |
| `volume inspect` | 볼륨 정보 확인 |
| `compose config` | YAML 설정 검증 |
| `compose up -d` | Compose 실행 |
| `compose down` | Compose 정리 |

#### 20. 복습 문제

**Q1. docker run과 docker start의 차이는?**

A. run은 새 컨테이너를 만들고 start는 기존 컨테이너를 실행한다.

**Q2. docker cp를 사용하는 이유는?**

A. 로컬 파일과 컨테이너 사이에 파일을 복사하기 위해서다.

**Q3. docker exec -i와** **`< 파일`****은 어떤 역할을 할까?**

A. 로컬 파일의 내용을 컨테이너 내부 프로그램의 표준 입력으로 전달한다.

**Q4. PostgreSQL 18에서 볼륨을 어디에 연결할까?**

A. 강의의 공식 이미지 구성에서는 `/var/lib/postgresql` 경로를 사용한다.

**Q5. docker compose config를 사용하는 이유는?**

A. Compose 설정을 해석하고 구성을 확인하며 오류를 찾기 위해서다.

**Q6. docker compose down 이후 데이터가 유지될 수 있는 이유는?**

A. 기본적으로 이름 있는 볼륨은 삭제하지 않기 때문이다.

#### 21. 추가 실습 체크리스트

- [ ] PostgreSQL 컨테이너 실행

- [ ] kant\_shop 데이터베이스 생성

- [ ] product 테이블 생성

- [ ] INSERT와 SELECT 실습

- [ ] SQL 파일을 docker cp로 복사

- [ ] docker exec -i로 SQL 실행

- [ ] 볼륨 생성과 inspect

- [ ] PostgreSQL 컨테이너 삭제 후 데이터 재확인

- [ ] compose.yaml 직접 작성

- [ ] Docker 명령어 치트시트 없이 실습

#### 22. 오늘의 학습 회고

오늘은 PostgreSQL을 Docker 컨테이너에서 실행하고 SQL로 데이터를 관리하는 방법을 학습했다.

특히 Docker CLI를 이용해 로컬 파일을 컨테이너에 복사하거나, SQL 파일을 표준 입력으로 전달하는 방법을 배웠다.

또한 Volume을 통해 컨테이너와 데이터를 별도로 관리하고, Docker Compose로 실행 환경을 재현하는 방법을 살펴봤다.

앞으로는 각각의 명령어를 외우는 데 그치지 않고 명령이 어디에서 실행되며 어떤 데이터에 영향을 주는지 이해하는 연습이 필요하다.

## 03. 검증 및 트러블슈팅

SQL 문법과 psql 메타 명령을 구분하고, 볼륨 설정 및 삭제 대상은 테스트 환경에서 확인한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] psql에서 데이터베이스·테이블 목록을 확인하고 SELECT를 실행한다.
- [ ] docker cp와 표준 입력으로 SQL 파일을 실행하는 방식을 비교한다.
- [ ] 새 테스트 데이터베이스에서 컨테이너 재생성 후 볼륨 데이터가 유지되는지 점검한다.
