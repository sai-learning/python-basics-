Write a program where the computer picks a secret number between 1 and 10, and the player keeps guessing until they get it right.
After each guess, tell the player if the guess was too low or too high. 
When they guess correctly, show how many attempts it took.
HOW TO SOLVE THE 
# STEP 1 : the computer picks randomly one variable 
# step 2 : the program asks the player for a guess 
# step 3: it compares the guess with 3 secret number 
   * if the guess is smaller point say it or print it as "too low!"
   * if the guess is bigger point say as it or print as "too high!"
   * if it matches print the number of attempts and stops comes out of loop
# step 4:  step 2 and 3 repeat until the guess is correct 
habit here : 1) what is the process(compare and give hints)
2) what is the output(messeage and the final attempt count)
solution 
step 1 Computer picks a random secret number
import random
secret_number = random.randint(1, 10)
Explanation:
Line 1:import random
import means bringing a module into our program.
random is a Python module that helps generate random values.
We need it because the computer must pick a number without us deciding it
