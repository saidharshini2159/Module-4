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
```
To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order
```
## Sample Output
```
Original Dictionary: {'c': 'Orange', 'a': 'Mango', 'd': 'Apple', 'b': 'Banana'}
Sorted by Keys: {'a': 'Mango', 'b': 'Banana', 'c': 'Orange', 'd': 'Apple'}
Sorted by Values: {'d': 'Apple', 'b': 'Banana', 'a': 'Mango', 'c': 'Orange'}
```

## Result

Thus, the Python program to sort a dictionary by its keys and values in alphabetical order was successfully executed, and the output was verified.
