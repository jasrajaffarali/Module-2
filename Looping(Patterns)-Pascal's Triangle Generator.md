# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
import math

n = int(input("Enter number of rows: "))

for i in range(n):
    print(" " * (n - i), end="")
    for j in range(i + 1):
        print(math.factorial(i) // (math.factorial(j) * math.factorial(i - j)), end=" ")
    print()

```

## Sample Output
<img width="1269" height="675" alt="{B04A60E0-E613-45B6-AA79-394677632398}" src="https://github.com/user-attachments/assets/91e9e6f3-b8eb-45fd-8e43-19df6f5e1bbd" />

## Result
The Python program to generate Pascal's Triangle for the given number of rows was executed successfully and the output was verified.
