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
def merge(dict1, dict2):
    merged_dict = {**dict1, **dict2}
    return merged_dict


if __name__ == "__main__":
    dict1 = {"a": 1, "b": 2, "c": 3}
    dict2 = {"c": 30, "d": 4, "e": 5}

    result = merge(dict1, dict2)
    print("First dictionary:", dict1)
    print("Second dictionary:", dict2)
    print("Merged dictionary:", result)
```
## Output
```
First dictionary: {'a': 1, 'b': 2, 'c': 3}
Second dictionary: {'c': 30, 'd': 4, 'e': 5}
Merged dictionary: {'a': 1, 'b': 2, 'c': 30, 'd': 4, 'e': 5}
```
## Result
The Python program successfully merges dict1 and dict2 using the ** unpacking operator inside the merge() function, combining their key-value pairs and overwriting duplicate keys ('c') with the value from dict2.
