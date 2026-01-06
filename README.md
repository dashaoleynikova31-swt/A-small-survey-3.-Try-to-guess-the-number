# A-small-survey-3.-Try-to-guess-the-number
I used simple functions and my knowledge to create this mini console game.


my_number = 28

while True:
  
  guess = int(input("Guess the number from 1 to 50, please: "))
  
  if guess > my_number:
      print("Much less!")
  elif guess < my_number:
      print("Much more!")
  elif guess == my_number:
      print("You're right!")
      break
  else:
      print("It's wrong! Try again please!")
