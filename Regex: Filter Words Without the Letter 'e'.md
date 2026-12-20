# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```
import re

words = ["apple", "banana", "cherry", "fig", "grape", "kiwi"]

# Match strings that do not contain 'e' or 'E'
filtered_words = [word for word in words if re.match(r"^[^eE]*$", word)]

print("Elements without 'e':", filtered_words)
```
## Output
```
Elements without 'e': ['banana', 'fig', 'kiwi']
```
## Result
Thus, the Python program to filter out and return all elements from a list that do not contain the letter 'e' using regular expressions was successfully written, executed, and verified.
