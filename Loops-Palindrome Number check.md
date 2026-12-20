## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program

num = int(input("Enter a number: "))

temp = num

rev = 0

while temp > 0:

  rev = (10 * rev) + temp % 10
  
  temp = temp // 10

if rev == num:

  print("The number is a palindrome.")
  
else:

  print("The number is not a palindrome.")
  
## Output

<img width="410" height="98" alt="Screenshot 2026-12-20 224810" src="https://github.com/user-attachments/assets/9d8a868e-013d-441c-957e-2f05d1247aab" /><img width="407" height="101" alt="Screenshot 2026-12-20 224817" src="https://github.com/user-attachments/assets/dc99a84f-9612-482d-b1b7-d7c4f8e13956" />

## Result

The program reverses the entered number using a `while` loop and checks if it matches the original to identify a palindrome.
