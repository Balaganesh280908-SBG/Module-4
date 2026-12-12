## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~
def merge(d1, d2):
    return {**d1, **d2}
dict1 = {"a": 1, "b": 2}
dict2 = {"b": 3, "c": 4}
merged_dict = merge(dict1, dict2)
print(merged_dict)
~~~
## Output
<img width="491" height="42" alt="image" src="https://github.com/user-attachments/assets/a0b50e23-5fd1-4405-a633-c7959ea6b921" />

## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator inside a function was successfully executed and verified.
