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
dict={'a':17,'f':5,'c':9,'d':8}
a=sorted(dict.items())
b=sorted(dict.items(),key=lambda item: item[1])
print(a)
print(b)
```

## Sample Output

<img width="635" height="200" alt="{F2BE04E7-7433-4C09-9487-29F08B690E6E}" src="https://github.com/user-attachments/assets/a823f94a-a5d5-4b10-8301-40fa9bf35c37" />

## Result
Code run successfully
