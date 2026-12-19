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
<img width="422" height="277" alt="image" src="https://github.com/user-attachments/assets/7ff42043-74f4-4dfd-bd18-2d7fa86b32a4" />

## Output
<img width="552" height="70" alt="image" src="https://github.com/user-attachments/assets/864caded-0c0b-42be-a055-8e5243ffc0ae" />

## Result
Thus the Given Program is Successfully Done
