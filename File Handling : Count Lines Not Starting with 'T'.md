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
```
with open("story.txt", "r") as file:
    count = 0
    for line in file:
        if line[0] != 'T':
            count += 1

print("No of lines not starting with 'T'=", count)
```
## Output
```
No of lines not starting with 'T'= 3
```
## Result
The program opened story.txt in read mode, iterated through each line, and checked if the first character was not 'T'. It counted 3 lines that did not start with 'T' and printed the total.
