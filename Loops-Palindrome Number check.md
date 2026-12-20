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
```
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print(num, "is a Palindrome")
else:
    print(num, "is not a Palindrome")
```

## Output
<img width="1268" height="675" alt="{8576B1DE-AAA4-460F-AEF1-9545F11AA030}" src="https://github.com/user-attachments/assets/a1eca436-7076-4c78-94dd-a4a77c58b15c" />


## Result
The Python program to check whether a given number is a palindrome using loops was executed successfully and the output was verified.
