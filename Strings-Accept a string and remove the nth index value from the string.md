🧹 Strings-Remove Nth Index Character from a String
🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

🧠 Algorithm
Define a function named remove that takes the input string as an argument.
Read the index n from the user input.
Initialize an empty string a to store the new string.
Iterate over each index of the string using a for loop.
Check if the current index i is not equal to n.
If i != n, append the character at index i to string a.
After the loop, return the modified string a.
Print the final result.
💻 Program
def remove(s, n):
    a = ""
    for i in range(len(s)):
        if i != n:
            a += s[i]
    return a


text = input("Enter a string: ")
n = int(input("Enter the index to remove: "))

if 0 <= n < len(text):
    result = remove(text, n)
    print("Modified string:", result)
else:
    print("Invalid index.")

Output
Enter a string: hello
Enter the index to remove: 1
Modified string: hllo
Result
The program successfully removes the character at index n from the given string and displays the updated string.
