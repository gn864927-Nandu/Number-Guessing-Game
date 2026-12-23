# Number-Guessing-Game

import random

print("Welcome to Number Guessing Game!")

secret_number = random.randint(1, 100)
attempts = 0

while True:
    guess = int(input("Guess a number between 1 and 100: "))
    attempts += 1

    if guess == secret_number:
        print("Congratulations! You guessed the correct number.")
        print("Total attempts:", attempts)
        break

    elif guess < secret_number:
        print("Too low! Try a higher number.")

    else:
        print("Too high! Try a lower number.")

