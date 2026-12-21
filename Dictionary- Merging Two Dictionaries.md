## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
dict1={'a':1,'b':2,'c':3,'d':4}
dict2={'d':2,'e':5,'r':6,'t':7}
print({**dict1,**dict2})
```
## Output

<img width="698" height="132" alt="{E83DC81B-A3B8-498A-8BF0-F182A5653527}" src="https://github.com/user-attachments/assets/a9937857-b87f-4577-a0e1-15ae3de7d3a4" />

## Result
Code run successfullly
