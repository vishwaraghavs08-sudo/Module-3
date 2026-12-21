Strings-Palindrome Check in Python (Without Built-in Functions)
🎯 Aim
To write a Python program to check whether the string "google" is a palindrome or not, without using built-in palindrome checking functions.

🧠 Algorithm
Assign the string "google" to a variable.
Reverse the string manually using slicing ([::-1]).
Compare the original string with the reversed string.
If they are equal, print that the string is a palindrome.
Otherwise, print that it is not a palindrome.
Execute the program.
🧾 Program
text = "google"
reversed_text = text[::-1]

if text == reversed_text:
    print(f"'{text}' is a palindrome.")
else:
    print(f"'{text}' is not a palindrome.")

Output
'google' is not a palindrome.
Result
The program checks whether "google" is a palindrome by reversing it with slicing ([::-1]) and comparing it to the original string, confirming that it is not a palindrome.
