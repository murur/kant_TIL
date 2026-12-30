# 2026-11-12 TIL | Docker 이미지·컨테이너·Compose

## 01. 학습 개요

- **학습일:** 2026-11-12
- **분류:** Docker
- **핵심 키워드:** image, container, run, exec, port, volume, compose
- **한 줄 요약:** Docker의 이미지·컨테이너·포트·볼륨과 Compose를 실습하며 개발 환경 재현 방식을 이해했다.
- [전체 학습 목차](../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

---

### PART 1. Docker 기본 개념

#### 1. Docker가 필요한 이유

프로그램을 실행할 때는 소스 코드뿐 아니라 Python 버전, 라이브러리, 운영 환경과 설정도 중요하다.

개발자마다 환경이 다르면 같은 코드가 다르게 동작할 수 있다.

Docker는 이런 환경을 이미지로 구성하여 비슷한 실행 환경을 재현할 수 있도록 해준다.

##### 핵심 장점

- 개발 환경의 일관성 유지
- 애플리케이션 실행 환경을 쉽게 구성
- 서비스를 독립된 컨테이너로 실행
- 이미지와 설정을 통한 환경 재현

#### 2. VM과 Docker의 차이

**VM(Virtual Machine)**

하드웨어를 가상화하여 운영체제를 포함한 독립적인 가상 컴퓨터를 실행한다.

**Docker Container**

운영체제 커널을 공유하면서 프로세스와 실행 환경을 격리한다.

##### 기억할 점

컨테이너는 일반적으로 VM보다 가볍게 실행할 수 있지만, 완전히 독립된 운영체제는 아니다.

#### 3. 이미지와 컨테이너

##### Docker Image

컨테이너를 만드는 데 사용하는 읽기 전용 템플릿.

```txt
docker pull nginx
```

##### Docker Container

이미지를 기반으로 생성된 실행 환경.

```txt
docker run nginx
```

##### Python과 비교

- 클래스: 이미지에 비유
- 인스턴스: 컨테이너에 비유

하나의 이미지로 여러 컨테이너를 만들 수 있다.

#### 4. Docker의 구성 요소

| 구성 요소 | 기능 |
| --- | --- |
| Docker CLI | 명령어 입력 |
| Docker Daemon | 컨테이너와 이미지 관리 |
| Docker Hub | 이미지 저장·배포 |
| Docker Image | 실행 환경의 템플릿 |
| Docker Container | 격리된 실행 환경 |

---

### PART 2. Docker 기본 실습

#### 5. 설치 확인

```txt
docker --version
docker compose version
docker info
```

##### 확인할 내용

- Docker CLI 설치 여부
- Compose 사용 가능 여부
- Docker Engine 정상 작동 여부

#### 6. hello-world 실행

```txt
docker pull hello-world
docker run hello-world
docker ps -a
```

##### 확인 포인트

`Hello from Docker!` 메시지가 출력되면 기본 컨테이너 실행 과정을 확인할 수 있다.

hello-world는 메시지를 출력한 뒤 종료된다.

##### 왜 docker ps -a를 사용할까?

```txt
docker ps
```

실행 중인 컨테이너만 표시한다.

```txt
docker ps -a
```

종료된 컨테이너까지 표시한다.

#### 7. Ubuntu 실습

```txt
docker pull ubuntu:24.04

docker run -it --name my-ubuntu ubuntu:24.04 bash
```

##### it의 의미

- `i`: 표준 입력 유지
- `t`: 가상 터미널 할당

##### Ubuntu 안에서 실행할 명령어

```txt
cat /etc/os-release
whoami
ls /
```

운영 환경과 현재 사용자를 확인한다.

##### 파일 생성

```txt
echo "hello docker" > /root/hello.txt
cat /root/hello.txt
```

##### 종료 및 재시작

```txt
exit
```

호스트 터미널에서:

```txt
docker start -ai my-ubuntu
```

##### 주의할 점

컨테이너 정지는 컨테이너 삭제와 다르다.

컨테이너를 정지했다가 재시작하면 내부 변경 사항은 유지된다.

---

### PART 3. 서비스별 컨테이너 실습

#### 8. Nginx와 포트 연결

Nginx는 웹 서버 소프트웨어다.

##### 컨테이너 실행

```txt
docker run -d --name my-nginx -p 8080:80 nginx
```

##### p 8080:80의 의미

```txt
내 컴퓨터 8080
      ↓
컨테이너 80
      ↓
    Nginx
```

브라우저에서 `http://localhost:8080`으로 접속할 수 있도록 한다.

##### run과 exec 차이

| 명령 | 역할 |
| --- | --- |
| `docker run` | 새 컨테이너 생성 |
| `docker exec` | 실행 중인 컨테이너에서 명령 실행 |

```txt
docker exec -it my-nginx bash
```

##### 주의

같은 호스트 포트를 다른 프로그램이 사용하고 있으면 포트 충돌이 발생할 수 있다.

#### 9. MySQL과 환경 변수

```txt
docker run -d --name my-mysql -e MYSQL_ROOT_PASSWORD=YOUR_PASSWORD -p 3306:3306 mysql:8.4
```

##### e란?

컨테이너에 환경 변수를 전달하는 옵션이다.

MySQL 예제에서는 데이터베이스의 root 비밀번호를 설정한다.

`YOUR_PASSWORD`는 실습용 비밀번호 자리표시자이므로 실제 프로젝트에서는 사용하지 않는 것이 좋다.

##### SQL 실습 예시

```txt
CREATE DATABASE shop;
USE shop;

CREATE TABLE product (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    price INT
);
```

##### 배운 점

컨테이너를 사용하면 운영체제에 데이터베이스 서버를 별도로 설치하는 과정을 줄일 수 있다.

#### 10. Redis

Redis는 빠른 데이터 접근이 필요한 기능에 자주 사용하는 Key-Value 저장소다.

##### 실행

```txt
docker run -d --name my-redis redis
docker exec -it my-redis redis-cli
```

이 예제는 호스트에 Redis 포트를 공개하지 않고 CLI 실습만 하는 복습용 구성이다.

##### 기본 명령어

```txt
PING
SET score 100
GET score
INCR score
GET score
```

##### TTL

```txt
SET session:test "login" EX 30
TTL session:test
```

30초 뒤 자동으로 만료되는 값을 저장한다.

##### 언제 활용할까?

- 임시 로그인 세션
- 캐시
- 카운터
- 일시적인 데이터 저장

#### 11. PostgreSQL과 Volume

##### Volume이란?

컨테이너와 별도로 데이터를 보관하는 Docker 관리 저장 공간이다.

##### 볼륨 생성

```txt
docker volume create pgdata
```

##### PostgreSQL 실행

```txt
docker run -d --name my-pg -e POSTGRES_PASSWORD=YOUR_PASSWORD -v pgdata:/var/lib/postgresql postgres:18
```

##### 중요한 질문

**Q. 컨테이너를 삭제해도 데이터가 유지될까?**

A. 데이터를 저장한 이름 있는 볼륨을 삭제하지 않고 새 컨테이너에 다시 연결하면 데이터를 재사용할 수 있다.

##### 주의할 점

PostgreSQL 18은 강의에서 `/var/lib/postgresql` 경로를 사용한다.

이전 버전의 볼륨 경로를 그대로 사용하면 문제가 발생할 수 있다.

---

### PART 4. Docker Compose

#### 12. Compose가 필요한 이유

여러 개의 컨테이너를 하나씩 실행하면 명령어가 길고 관리가 복잡해질 수 있다.

Compose는 실행 설정을 YAML 파일에 작성하여 여러 서비스를 함께 관리한다.

#### 13. compose.yaml 이해하기

```txt
services:
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: "YOUR_PASSWORD"
    volumes:
      - pgdata:/var/lib/postgresql

  cache:
    image: redis

volumes:
  pgdata:
```

##### 주요 구성

| 키 | 의미 |
| --- | --- |
| `services` | 실행할 서비스 목록 |
| `image` | 사용할 Docker 이미지 |
| `environment` | 환경 변수 |
| `ports` | 포트 연결 |
| `volumes` | 데이터 저장 공간 연결 |

위 예제는 원리를 이해하기 위한 간소화된 구성이다. 강의에서는 앞서 생성한 `pgdata`를 `external: true`로 연결하는 예제를 사용한다.

#### 14. Compose 실행

```txt
docker compose config
docker compose up -d
docker compose ps
docker compose down
```

##### 명령어 설명

`config`: YAML 설정 검증

`up -d`: 서비스 생성 및 백그라운드 실행

`ps`: 서비스 상태 확인

`down`: Compose 서비스 종료 및 컨테이너·네트워크 제거

##### 기억할 점

Compose는 여러 컨테이너를 하나의 프로젝트처럼 실행하고 관리할 수 있도록 한다.

---

### PART 5. 복습과 회고

#### 15. 명령어 요약

| 명령어 | 핵심 의미 |
| --- | --- |
| `pull` | 이미지 받기 |
| `run` | 컨테이너 만들고 실행 |
| `ps` | 컨테이너 확인 |
| `exec` | 컨테이너 내부 명령 실행 |
| `logs` | 로그 확인 |
| `stop` | 정지 |
| `start` | 다시 시작 |
| `rm` | 컨테이너 삭제 |
| `rmi` | 이미지 삭제 |
| `volume create` | 볼륨 생성 |
| `compose up` | 서비스 실행 |
| `compose down` | 서비스 종료 및 정리 |

#### 16. 자주 만나는 오류

**포트 충돌**

```txt
port is already allocated
```

같은 호스트 포트를 이미 사용하고 있을 때 발생할 수 있다.

**컨테이너 이름 충돌**

```txt
container name is already in use
```

기존 컨테이너가 같은 이름을 사용하고 있다.

**패키지 설치 실패**

```txt
Unable to locate package
```

패키지 목록 갱신이 필요한 경우가 있다.

```txt
apt update
```

**데이터베이스 연결 실패**

환경 변수 누락이나 서비스 초기화가 완료되지 않은 경우를 확인한다.

```txt
docker logs my-mysql
```

위 사례들은 강의의 오류 대응 예시이며 실제 발생한 개인 오류로 기록한 것은 아니다.

#### 17. 복습 문제

**Q1. Docker Image와 Container의 차이는?**

이미지는 실행 환경을 정의하는 템플릿이고 컨테이너는 이를 기반으로 만든 실행 인스턴스이다.

**Q2.** **`docker run`****과** **`docker exec`****의 차이는?**

`run`은 새로운 컨테이너를 생성하고, `exec`는 실행 중인 컨테이너에서 명령을 실행한다.

**Q3.** **`-p 8080:80`****은 어떤 의미일까?**

호스트의 8080 포트를 컨테이너의 80 포트로 연결한다.

**Q4. Docker Volume을 사용하는 이유는?**

컨테이너를 삭제하거나 교체할 때도 데이터를 저장하고 재사용하기 위해서다.

**Q5. Docker Compose를 사용하는 이유는?**

여러 컨테이너의 설정과 실행을 하나의 구성 파일로 관리하기 위해서다.

#### 18. 추가 실습

- Docker 설치와 Engine 상태 확인

- hello-world 실행

- Ubuntu 컨테이너에 접속

- Nginx 웹 페이지 수정

- MySQL에서 상품 테이블 생성

- Redis 카운터와 TTL 실습

- PostgreSQL 볼륨 데이터 보존 확인

- Compose로 두 서비스 실행

- 실제 오류 메시지와 해결 과정 기록

#### 19. 오늘의 학습 회고

오늘은 Docker가 필요한 이유부터 이미지, 컨테이너, 네트워크, 데이터 저장 방법까지 배웠다.

처음에는 명령어가 많아 보이지만 각 명령어가 어떤 역할을 하는지 이해하면 외우기가 조금 더 쉬워질 것 같다.

특히 이미지와 컨테이너의 관계, `run`과 `exec`의 차이, Volume으로 데이터를 보존하는 원리가 중요한 개념이었다.

앞으로는 강의 명령어를 직접 실행하면서 출력 결과를 확인하고, Docker Compose를 활용해 개발 환경을 구성하는 연습을 해봐야겠다.

## 03. 검증 및 트러블슈팅

문서에 있는 오류 사례는 학습용 예시다. 실제로 재현할 때는 기존 데이터 볼륨을 삭제하지 않고 별도 테스트 환경을 사용한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] docker run과 docker exec의 차이, ps와 ps -a의 차이를 설명한다.
- [ ] 포트 매핑에서 호스트 포트와 컨테이너 포트를 구분한다.
- [ ] 테스트용 볼륨에 데이터를 저장하고 컨테이너를 재생성해 데이터가 남는지 확인한다.
