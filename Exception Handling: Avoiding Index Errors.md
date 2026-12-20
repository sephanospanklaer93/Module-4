# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
count = 0

with open("story.txt", "r") as file:

for line in file:

    if line and line[0] != "T":
    
        count += 1
print("Number of lines not starting with 'T':", count)

## Output
<img width="385" height="67" alt="749478332-ccba7768-8b67-4c6f-87d4-d52eb667715e" src="https://github.com/user-attachments/assets/5ec964dc-91b7-4e0c-96f3-cafb8e8363fb" />

## Result
program has been executed successfully

