# python
파이썬 프로그램
import random

def play_game(level):
    max_num = 50 if level == 'EASY' else 100
    answer = random.randint(1, max_num)
    attempts = 0

    print(f"숫자를 맞춰보세요! (1 ~ {max_num})")
    while True:
        try:
            guess = int(input("입력: "))
            attempts += 1
            if guess < answer:
                print("UP!")
            elif guess > answer:
                print("DOWN!")
            else:
                print(f"정답입니다! 시도 횟수: {attempts}")
                break
        except ValueError:
            print("숫자를 입력해주세요.")

def choose_level():
    while True:
        level = input("난이도 선택 (EASY/HARD): ").strip().upper()
        if level in ['EASY', 'HARD']:
            return level
        else:
            print("잘못된 입력입니다.")

level = choose_level()
play_game(level)
