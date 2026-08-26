# ECE-2112-PA-1
Made by: Henley Lorin M. De Guzman | 2ECEB

This repository contains the Programming Assignment #1 for the course ECE2112 "Advanced Computer Programming and Algorithms" in the A.Y. 2026 - 2027. This assignment covers three Python programming problems related to Module 1, titled Base Computing with Python.

# **A. WORD ROTATION PROBLEM**

Create a function named rotate word( ) that accepts a non-empty string. Move the first character of the string to the end while keeping all remaining characters in their original order.

The following functions and methods were used in this problem:

1) 'rotate_word(text)' - The function that will be defined.
2) 'text[1: ] + text[0]' - A function that slices a character and puts it at the end.

Example: rotate_word("python") --> 'ythonp'

This built-in function and methods were combined to create a program that executes properly:

``` python
def rotate_word(text): #defines the function rotate_word
    return text[1: ] + text[0] 
    # text [1: ] - slices the first character to separate it to the rest of the characters
    # text[0] - grabs the first character to put it to last
```

# **B. USERNAME BUILDER PROBLEM**

Create a function named make username() that accepts two strings: first name and last name.

The following functions and methods were used in this problem:
1) 'make_username(first_name, last_name):' - The function that will be defined.
2) 'first_name + "." + last_name' - The result of the function.

Example: make_username("Alan", "Turning") --> 'alan.turning'

This built-in function and methods were combined to create a program that executes properly:

``` python
def make_username(first_name, last_name): #defines the function make_username
    #converting first name to lowercase and slicing out spaces
    first_name = first_name.lower() 
    first_name = first_name.replace(" ", "")
    
    #converting last name to lowercase and slicing out spaces
    last_name = last_name.lower()
    last_name = last_name.replace(" ", "")

    return first_name + "." + last_name #returning first and last name in a username format
```

# **C. BOOKEND SWAP PROBLEM**

A function that returns the exchange position of the first and last elements without moving the middle element.

The following functions and methods were used in this problem:

1) 'swap_bookends(items)' - The function that will be defined.
2) '[first] + middle + [last] - Changing the position of the first and the last without moving the middle.

Example: 'swap_bookends(["red", "green", "blue"]) --> ['blue', 'green', 'red']

This built-in function and methods were combined to create a program that executes properly:

``` python
def swap_bookends(items): #defines the function swap_bookends
    first, *middle, last = items #unpacking the sequence in a form
    
    return [last] + middle + [first] #exchanging the position of the first and last while the middle stays put
```

Thank you for reading!

Programming Assignment #1: https://github.com/deguzmanhenleylorin/ECE-2112-PA-1/blob/main/Programming%20Assignment%20%231.ipynb

#### **READ ME FILE HISTORY: **

August 26, 2026 - Initial README output uploaded.
