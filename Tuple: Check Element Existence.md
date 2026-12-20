# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
data = ('p', 'y', 't', 'h', 'o', 'n', 8, 10)

has_n = 'n' in data
has_8 = 8 in data

if has_n and has_8:
    print("Both 'n' and 8 exist in the tuple.")
else:
    print(f"Exists -> 'n': {has_n}, 8: {has_8}")
```
## Output
```
Both 'n' and 8 exist in the tuple.
```
## Result
Thus, the Python program to check whether the elements 'n' and 8 exist within a given tuple was successfully written, executed, and verified.
