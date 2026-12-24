# 2026-11-06 TIL | 가위바위보 과제 실습

- **학습일:** 2026-11-06
- **분류:** Python/Basics
- **핵심 요약:** 과제 풀이 중…
- [전체 학습 목차](../../README.md)

---

```py
# 가위 바위 보 게임 (3판 2선승제)
import random

# 번호와 손 저장한 딕셔너리 생성
# 대문자로 작성하면 변하지 않는 상수 라는 개발자간의 약속
HANDS = {1:"가위", 2:"바위", 3:"보"}

# 게임 타이틀 출력
def show_title():
    print("="*40)
    print("가위/바위/보 게임")
    print("="*40)

# 플레이어 이름 입력
def ask_name():
    name = input("플레이어 이름을 입력하세요.").strip()
    if name == "":
        name = "게스트"
    return name

# 게임의 전체 루프
def main():
    show_title()
    name = ask_name()

    computer_number = random.randint(1, 3) # 1, 2, 3
    print(f"{name}님, 컴퓨터는 {HANDS[computer_number]}를 냈습니다.")

# 게임 시작
main()
```

> 원본은 과제 풀이 중 작성한 부분 코드다. 완료된 게임 전체 구현으로 보지 않는다.
