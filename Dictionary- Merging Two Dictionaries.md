# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```python
dictionary = {
    "banana": 3,
    "apple": 1,
    "cherry": 2,
    "date": 4
}
```

## Sample Output
<img width="355" height="172" alt="749475845-4829c662-d3c6-4687-8b9a-3301e4acb81f" src="https://github.com/user-attachments/assets/e092395a-ae96-4af0-b7e4-e3a76b2feeba" />

## Result
program has been executed successfully

