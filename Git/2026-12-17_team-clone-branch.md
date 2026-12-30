# 2026-12-17 TIL | Git 팀 저장소 복제·브랜치 생성

## 01. 학습 개요

- **학습일:** 2026-12-17
- **분류:** Git
- **핵심 키워드:** git clone, cd, fetch, pull, checkout -b, origin
- **한 줄 요약:** OPICK 팀 저장소를 복제하고 프로젝트 폴더·원격·작업 브랜치를 확인했다.
- [전체 학습 목차](../README.md)

**목차**

- [핵심 개념 및 실습](#02-핵심-개념-및-실습)
- [검증 및 트러블슈팅](#03-검증-및-트러블슈팅)
- [복습 체크리스트](#04-복습-체크리스트)

## 02. 핵심 개념 및 실습

> **한 줄 요약:** 팀 저장소를 복제한 뒤, Git 명령은 복제한 프로젝트 폴더 안에서 실행해야 한다는 걸 확인했다. 아직 없는 작업 브랜치는 `git checkout -b`로 만들고 바로 이동했다.

### 상세 학습 순서

1. 저장소 주소를 그대로 입력해 복제하기
2. `git pull`과 `git fetch origin` 오류의 원인
3. 작업 브랜치 만들기
4. 다시 실습할 때 쓸 명령과 확인 포인트

### 1. 저장소 주소를 그대로 입력해 복제하기

처음에는 홈 폴더에서 `ls`로 폴더를 확인하고, 팀 프로젝트를 둘 위치인 `kant_study`로 이동했다.

```bash
ls
cd ~/kant_study
```

첫 시도에는 저장소 주소를 `< >`로 감쌌다.<br>zsh에서는 `<`를 입력을 파일에서 읽는 기호로 해석하기 때문에 주소가 그대로 Git에 전달되지 않았고, `no such file or directory`가 나왔다.

다음 시도에는 주소 뒤에 붙은 역슬래시 때문에 `ls`가 별도 명령으로 실행되지 않았다.<br>실제 오류에 나온 주소 끝이 `opick.gitls`였고, Git도 `Cloning into 'opick.gitls'...`라고 표시했다.<br>이때의 `Repository not found`는 제대로 된 저장소 주소가 아니라 **뒤에** **`ls`****가 붙은 주소**를 요청했을 때 나온 결과다.

주소만 남겨 다시 실행하니 `Cloning into 'opick'...`이 표시되고, 파일을 받는 과정과 `Resolving deltas`가 완료됐다.

```bash
git clone https://github.com/Elysia0215/opick.git
```

여기서 `clone`은 원격 저장소를 다운로드해 **현재 위치 아래에** **`opick`** **폴더를 만드는 명령**이다.<br>현재 터미널 위치는 여전히 `kant_study`다. 폴더가 생겼다고 터미널이 자동으로 그 안에 들어가는 건 아니다.

### 2. pull과 fetch가 실패한 이유: 아직 프로젝트 폴더 밖이었다

복제가 끝나고 바로 실행한 `git pull`은 `There is no tracking information for the current branch`를 출력했다.<br>현재 브랜치가 어느 원격 브랜치의 변경사항을 당겨올지 연결되어 있지 않다는 뜻이다.

이어서 실행한 `git fetch origin`은 `'origin' does not appear to be a git repository`를 출력했다.<br>바로 앞에서 복제는 성공했으므로, 이 메시지만 보고 팀 저장소 접근 권한이 없다고 판단할 필요는 없었다.<br>터미널 기록상 아직 `opick` 폴더에 들어가기 전이었다.

```bash
cd opick
git fetch origin
```

폴더에 들어간 뒤에는 같은 `git fetch origin`에서 오류가 나오지 않았다.<br>`origin`은 복제해 온 원격 저장소에 Git이 기본으로 붙여주는 이름이다.

**코드 보고 보충한 설명**

- `git fetch origin`: 원격 브랜치나 커밋 정보를 로컬에 가져온다. 현재 브랜치나 작업 파일에는 자동으로 합치지 않는다. 새로 가져올 내용이 없으면 출력 없이 끝날 수 있다.
- `git pull`: 원격 변경을 가져온 다음 현재 브랜치에 반영한다. 인수 없이 실행하려면 일반적으로 현재 브랜치에 추적 대상이 설정되어 있어야 한다.
- 비슷한 오류를 만나면 먼저 `pwd`로 현재 폴더, `git rev-parse --show-toplevel`로 Git이 보는 저장소 최상위 폴더, `git remote -v`로 연결된 원격 주소를 확인한다. 잘못된 폴더에서 `origin`을 다시 붙이는 것보다 이 확인이 먼저다.

### 3. 존재하지 않는 작업 브랜치는 만들고 이동하기

처음 실행한 명령은 아래와 같다.

```bash
git checkout feature/opick
```

Git은 `pathspec 'feature/opick' did not match any file(s) known to git`를 보여줬다.<br>이 시점에 `feature/opick`이라는 이름으로 전환할 수 있는 브랜치를 찾지 못했다는 뜻이다.<br>기존 브랜치로 이동할 때는 `checkout`만 쓰지만, 새 브랜치를 만들 때는 `-b`가 필요하다.

```bash
git checkout -b feature/opick
git branch
```

`-b`를 붙이면 **현재 커밋을 기준으로 새 로컬 브랜치를 만들고 그 브랜치로 바로 이동**한다.<br>실습에서는 `Switched to a new branch 'feature/opick'`이 출력됐고, 터미널 프롬프트에도 작업 위치가 `~/kant_study/opick`, 브랜치가 `feature/opick`으로 표시됐다.<br>여기까지는 내 컴퓨터에 브랜치를 만든 상태다. 이 기록에는 브랜치를 GitHub에 올리는 `push`나 PR 생성은 없다.

### 4. 다시 실습할 때 쓸 순서

처음 받는 경우에만 첫 두 줄을 실행한다. 이미 폴더가 있으면 `cd ~/kant_study/opick`부터 시작한다.

```bash
cd ~/kant_study
git clone https://github.com/Elysia0215/opick.git
cd ~/kant_study/opick
pwd
git remote -v
git status -sb
git fetch origin
git branch -a
```

내 작업 브랜치가 아직 없다면 `git checkout -b feature/opick`으로 만들고, 이미 만들었다면 `git checkout feature/opick`으로 이동한다.<br>마지막에 `git branch --show-current`를 실행하면 현재 브랜치 이름만 바로 확인할 수 있다.

**오늘 기억할 것:** `clone`은 폴더를 만들고, `cd`는 작업 위치를 바꾸고, `checkout -b`는 브랜치를 만들고 이동한다. Git 오류가 나면 명령을 반복하기 전에 **지금 어느 폴더에서 어느 브랜치를 보고 있는지**부터 확인한다.

기록 근거: 2026년 12월 17일 수업 중 터미널 실행 기록. 위의 확인 명령 중 일부는 다음 실습용으로 덧붙였다.

## 03. 검증 및 트러블슈팅

복제 주소의 꺾쇠·역슬래시와 잘못된 작업 폴더 때문에 오류가 발생했던 기록이다. 명령 재실행 전에 위치와 원격부터 확인한다.

## 04. 복습 체크리스트

아래 항목은 다시 복습할 때 직접 확인한다. 완료 여부는 원래 기록에 근거하며 새로 체크하지 않았다.

- [ ] pwd와 git rev-parse --show-toplevel로 현재 위치를 확인한다.
- [ ] git remote -v와 git branch --show-current를 확인한다.
- [ ] clone/fetch/pull/checkout -b의 역할을 구분하고 작업 브랜치를 새로 만들어 본다.
