# KWK-Guessing-Game
# guessing game with warmer/colder aspect

import random

number = random.randint(1,100)
print("I'm thinking of a number between 1-100. Can you guess it?")
print("The way this works is that if your guess is within 10 of my number, you're warm")
print("However, if your guess is more than 10 away from my number, you're cold")
print("If your guess is closer than the last, you're getting warmer")
print("If it's the opposite, you're getting colder")

def guessNumber():
  while True: 
    guessNumber = ('> ')

    if guess.isDecimal()
      return int(guess)
      print("Invalid input! You must enter a number between 1-100")

    if guess < 1:
      print("Too small! This won't count")
    if guess > 100:
      print("Too big! This won't count")
      continue

for i in range(10):
  print("There are {} guesses left." .format(10-i))

  guess = guessNumber
  if guess == number:
    print("Your guess is just right! You win!!!")
    break

guesses.append(guess)

if guesses[-2]:
  if abs(number - guess) > abs(number-guesses[-2]):
    print("Colder")
  else:
    print("Warmer")

else:
  if abs(number - guess) <= 10:
    print("Warm")
  else:
    print("Cold")

# wasn't too sure if I should keep the code below, or if it would just show alongside the warm/cold comments

if guess > guessNumber:
  print("Nope! This guess is too high")
if guess < guessNumber:
  print("Not quite! This is too low")

if guess == guessNumber:
  print("Congrats! You guessed the right number!")
else: 
  print("Close but not close enough. Better luck next time!") 
