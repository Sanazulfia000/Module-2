SANA ZULFIA S (26002394)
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
<img width="602" height="475" alt="image" src="https://github.com/user-attachments/assets/c4fe7bca-6875-410d-8f97-bfe20239b65a" />

## Output
<img width="1132" height="304" alt="image" src="https://github.com/user-attachments/assets/8169e9da-0c92-4158-b08d-bae23a83983a" />


## Result
Successfully wrote a Python program that checks whether a given number is a **palindrome** using loops.
