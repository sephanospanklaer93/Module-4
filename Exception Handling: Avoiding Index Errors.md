# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
list1 = [10, 20, 30, 40]

try:

element = list1[5]

print("Element at index 5:", element)

print("Status: Index access succeeded.")
except IndexError:

print("You're out of list range")

print("Status: Index access failed.")

## Output
<img width="381" height="70" alt="749477780-38104dc1-63ca-4e7f-98fe-4d471ba334a5" src="https://github.com/user-attachments/assets/d2cfbc64-b8d4-428d-9770-6a575e3ac612" />

## Result
program has been executed successfully
