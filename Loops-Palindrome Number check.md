<img width="631" height="277" alt="image" src="https://github.com/user-attachments/assets/6a747cf4-a9ec-4c97-9c31-c9cbb5909d9e" />## Loops in Python: Palindrome Number Checker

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
```
num = int(input())
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("Palindrome")
else:
    print("Not a Palindrome")
```
## Output
<img width="631" height="277" alt="image" src="https://github.com/user-attachments/assets/33c70304-9ff5-476e-912f-b51d99a9440d" />

## Result
Thus, the Python program checks whether a given number is a **palindrome** using loops.
