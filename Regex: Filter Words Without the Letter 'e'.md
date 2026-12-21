Regex in Python: Filter Words Without the Letter 'e'
🎯 Aim
To write a Python program that filters out and returns all elements from a list that do not contain the letter 'e', using regular expressions (regex).

🧠 Algorithm
Import the re module.
Initialize an empty list l1 to store results.
Define a list of words:
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
Iterate through each word in the list:
Use re.search(r"e", i) to check if the word contains 'e'.
If not, append the word to l1.
Print the final filtered list.
🧾 Program
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print("Original list:", items)
print("Words without 'e':", l1)
Output
Original list: ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
Words without 'e': ['goal', 'sit']

Result
The program successfully filters and returns all words that do not contain the letter 'e' using regular expressions.
