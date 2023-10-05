
# Link to CS50P Lecture 0 Video

https://www.youtube.com/watch?v=JP7ITIXGpHk&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=2

# Functions, Variables

## Hello.Py

Any file that you create with the extension "Py" is a Python file.

![Screenshot from 2023-09-18 21-20-22](https://github.com/webdevkeenan/study-journal/assets/42125735/9b0529c5-4f3c-4cfd-af95-3bfec10ec2a8)


## Python Interpreter

Computers only understand zeros and ones. Python is not only a language of code but an interpreter that translates the code into zeroes and ones that the computer can understand. You install Python on your computer. (Sometimes it is preinstalled on some operating systems like Linux.)

* Note Control + L clears the Python Interpreter in Linux (As well as other outputs.)

![Screenshot from 2023-10-04 20-38-30](https://github.com/webdevkeenan/study-journal/assets/42125735/946c9cdf-1d99-4e98-8b08-079e03a810c9)


## Command Line Interface

Python can from Linux/Mac using the command line interface. (C.L.I)
Just type in "python" or "python3" and hit enter. The 3 arrows (>>>) are the prompt that replaces the $ (Bash prompt). You can quit the program by entering: quit() and hitting the enter key. Think of the command line like a "printer". You type your code and print it out. Just like a physical printer. You can not edit what you printed.

![Screenshot from 2023-09-18 21-48-15](https://github.com/webdevkeenan/study-journal/assets/42125735/5a496533-6a5f-476a-9e64-06785d98e855)


## Functions, arguments, and side effects.

Functions are very basic actions or verbs that the computer will know what to do for you.

```
print()
```

An argument is an input to a function that somehow influences it's behavior. (Within the parenthesis of a function)

```
print("hello world")

```

A Side effect modifies a state variable values outside of it's local environment. It can be visual or audio. In the example below the printed word "Hello, World" is the side effect.

![Screenshot from 2023-09-19 21-02-06](https://github.com/webdevkeenan/study-journal/assets/42125735/6fa53d80-ef21-489a-9c29-fd465d15c771)


## Bugs and Debugging

Mistakes in your program/code.  Bugs are mistakes in your problem to solve. Computers take you literally and will not work. The example below will not run because it is missing a closing parenthesis. 

```
print("hello, world"

```

## VS Code

VS Code is a Integrated Development Environment. It's purpose is to allow you to write code. You can use the terminal and git from within VS Code.

## Return Values and Variables

You can think of a return value asking a question to a function and the function returning an answer. YOu need to use a variable to get a return value. A variable can store a value. Create descriptive terms when naming variables. The main purpose of using variables is to store data to reuse (call) it later.

A single = sign is the assignment operator. You want to assign from right to left.

```
name = input("What's your name? ")
print("hello,")
print(name)

'''
Output:
What's your name? Keenan
hello,
Keenan
'''

```

## Comments and Pseudocode

The Hash # symbol is used in Python to write notes. The computer will ignore these characters and you can explain your code.

Pseudocode is a way to create a outline for creating projects. It's a good idea to comment your code every one or few lines. Other languages besides python also have comments. It breaks a bigger problem down into smaller tasks to complete.

```

# Ask user for their name 
name = input ("What's your name? ")

# Say hello to user
print("hello,")
print(name)

```

To create multi-line comments you can use 3 double line quotation marks above and below your code. You can also use single quotes as well:


```
"""

I am a multi-line comment.
I will not interfere with your program.

"""

'''
I am also a multi-line comment
That will not interfere with your code.
'''
```


## Multiple Function Arguments

If you separate the inputs of a function with a comma you can pass in several arguments.

```
# Ask user for their name
name = input("What's your name? ")

(Enter Keenan)

# Say hello to user
print("hello, " + name)

'''
Output: 
hello,  Keenan
'''

```

You can concatenate str (string) with a + sign. The plus sign is not used strictly used for math in programming. You also use the plus some to assign a variable. Concatenation means "join together". Join the data on the left and right. 

Are strings are characters and not numbers. (Words)

```
# Ask user for their name
name = input("What's your name? ")

# Say hello to user
print("hello, " + name)

```

When you pass multiple arguments to print, it automatically inserts a space for you. We can solve this by adding a 2nd print function.

```
print("hello, ")
print(name)
```

## Named Parameters

A computer language's support for function calls to clearly associate each with a given parameter within the function call. Ex: SEP="" (Separtor), or END="" for the line ending.

Positional Parameters. (1 , 2) The order of how parameters are used in a function.



```
# Ask user for their name
name = input("What's your name? ")

# Say hello to user
print("hello, ", end="")
print(name)

'''
Output:
hello, (data in variable name)
'''


```

## Escaping Characters
What If you want to print a quote? ("With a string") 
Use single quotes on the outside.

```
# Say hello to user
print('"hello, "friend"')

```

You can also use a back slash as an escape character. \

```
# Say hello to user
print("hello, \"friend\"")

'''
Output: hello, "friend"
'''

```

## F-strings

A new feature of Python that tells Python to format stuff in a string in a special way.

```
# Ask user for their name
name = input("What's your name? ")

# Say hello to user
print(f"hello, {name}")


```

## String-Methods

[docs.python.org/3/library/stdtypes.html#string-methods](docs.python.org/3/library/stdtypes.html#string-methods)

What can we do if the user does not cooperate with the input?

```
# Ask user for their name
name = input("What's your name? "

# Say hello to user 
print(f"hello, {name}")

Terminal: (Let's pretend one is here)

$ python hello.py
What's your name?        Keenan

'''
Output: 
hello,       Keenan
'''

```

**We can use a string method to fix this problem. String Methods are functions. Research on Python.org to find the method that will solve your problem.**

```

# Ask user for their name
name = input("What's your name? ")

# Remove whitespace from str
name = name.strip()

# Say hello to user 
print(f"hello, {name}")

Terminal: (Let's pretend one is here)

$ python hello.py
What's your name?        Keenan

'''
Output: 
hello, Keenan
'''

```
We can also capitalize the input automatically. 

```

# Ask user for their name
name = input("What's your name? ")

# Remove whitespace from str
name = name.strip()

# Capitalize name
name = name.capitalize()

# Say hello to user 
print(f"hello, {name}")

Terminal: (Let's pretend one is here)

$ python hello.py
What's your name?        keenan

'''
Output: 
hello, Keenan  
'''



```

**This method will only capitalize the first letter of the first word. If we want to capitalize the first letter of each word. We can use the "title" method to correct this issue.**

```

# Ask user for their name
name = input("What's your name? "

# Remove whitespace from str
name = name.strip()

# Capitalize name
name = name.title()

# Say hello to user 
print(f"hello, {name}")

Terminal: (Let's pretend one is here)

$ python hello.py
What's your name?        keenan

'''
Output: 
hello, Keenan Speaks
'''


```
**We can also chain methods/functions.**

```

# Ask user for their name
name = input("What's your name? "

# Remove whitespace from str and capitalize user's name.
name = name.strip().title()

# Say hello to user 
print(f"hello, {name}")

Terminal: (Let's pretend one is here)

$ python hello.py
What's your name?        keenan

'''
Output: 
hello, Keenan Speaks 
'''

```
**We can also chain methods in the first line of this example to shorten the code. When we have fewer lines of code we have fewer opportunities for mistakes. But honestly it is up to personal preference.**

```
# Ask user for their name
name = input(What's your name? ").strip().title()

# say hello to user
print(f"hello, {name}")

```

## Style

There is no right or wrong answer when coding. But one should try to make his/her code more readable for their self (when they comeback to the code months or even years later.) and other programmers. Although some companies may require everyone to adapt to their style. In short: **Always be able to explain your code.**

## Split

The Split method splits a string into a list where each word is a list item:

```
# Ask user for their name
name = input("What's your name? ").strip().title()

# Split user's name into first name and last name.
first, last = name.split(" ")

# Say hello to user
print(f"hello, {first}")

'''
Output:
hello, Keenan 
'''

```

The space (" ") within the split parameter/argument allows creates a "split" on that specific character. Think of it like a selector.

## Integers and Operators

int or Integers are whole numbers. Ex: -2 and 2 are integers.

Operators: 
```
+ : Plus Operator

- : Minus Operator

* : Multiplication Operator

/ : Division Operator 

% : Modulo Operator (Calculates the remainder. The remainder that is calculated is called the Modulus.)
```
### The python interpreter.

An interactive mode. Type Python or Python3 into the terminal (CLI)

Represented by the >>> symbols. You can use this feature to return values without using the Print() function

![Screenshot from 2023-09-24 13-56-23](https://github.com/webdevkeenan/study-journal/assets/42125735/8104b634-f7ea-4b90-8959-508f8b499420)


## Calulator.py 

You can use Python as a fancy calculator.

![Screenshot from 2023-09-24 14-04-23](https://github.com/webdevkeenan/study-journal/assets/42125735/897b2790-6088-40a2-9e13-b8cabf2920a6)


## Type Conversion

Capitalization matters when using variables. We can use Type conversion functions to change one form of data into another.

Be careful because data is often seen as strings (str) when using variables. So when you do something like: 

```
x = 8
y = 9

z = x + y

print(z)

'''
Output: 89
'''

```

You must use the int() function to ensure that numbers are actually numbers so that they can be calculated.

```
x = int(8)
y = int(9)

z = x + y

print(z)

'''
Output: 17
'''

```

### Nested Functions

**Don't forget that you can "Nest" Functions** 
Meaning that the return value of the inner function becomes the input to the outer function. In the example below the input is passed to the int function and than converted. 


```
x = int(input("What's x? "))
y = int(input("What's y? "))

z = x + y

print(z)


```


When you make code "smaller" and more succinct you have less room for mistakes. You don't want to write code that makes you "think" too much. The code below works but is a terrible way to write code because it is difficult to tell exactly what is going on.


```
print(int(input("What's x? ")) + int(input("What's y? "))

```


## Floating Point Values

A "float" is a number with a decimal point. We use the float() function to convert data into a decimal.

```
x = float(input("What's x? "))
y = float(input("What's y? "))

print(x + y)

'''
Output: 
What's x? 1.2
What's y? 3.4
4.6
'''

```
We can also round to the nearest integer.  We can use the round(number[, ndigits]) function to accomplish this.


This is how the function looks in the python documentation: 

```
round(number[, ndigits])
```

round(number[, ndigits]) is a built in function. 
Not only are we given the name of the function but it's available parameters.

If round(number[, ndigits="None"]) or if "ndigits" is omitted. The number entered is rounded to the nearest integer.  




This is an example of how it works with the python interpreter.

```
>>> round(6.7)
>>> 7

```
*Note remember that you don't have to use print with the interpreter and sometimes you shouldn't. Like when calculating numbers.

Here's an example When using python from the file. (hello.py)
Here we use the print function. You can also use None to represent the Ndigit and round to the nearest integer. Remember to capitalize the first letter of "None"


```
print(round(2.5, None))

'''
Output: 3
'''

```
*Note The [] brackets when reading the documentation are used to note an an option. The round option will work without it.

```
>>> round(2.6)
>>> 3

```

You can also calculate the rounded number of the calculation of floating point values. 

```
x = float(input("What's x" ))
y = float(input("What's y" ))

z = round(x + y)

print(z)

'''
Output = 
What's x? 1.2
What's y? 3.4
5
'''

```

This program still works whether or not we use an integer and the round function.

```
x = float(input("What's x" ))
y = float(input("What's y" ))

z = round(x + y)

print(z)

'''
Output = 
What's x? 999
What's y? 1
1000
'''


```


### N-digits
Are used to round to the floating point value to specify how many digits we want after the decimal.

```
>>> round(150.555, 2)
>>> 150.56

```

## Numeric Formatting

In the U.S. we format numbers using commas after every triple of digits. We use periods for decimal points. We can use the f-string to do that. We can use a colon after the variable within the brackets {}
The number will be automatically formatted for you. 

*Note Floats cannot represent numbers infinitely. Computers have finite amount of memory. 

Look this crap up in the docs to confirm how it works before use! 

[https://docs.python.org/3/reference/lexical_analysis.html#f-strings](https://docs.python.org/3/reference/lexical_analysis.html#f-strings)

```

x = float(input("What's x" ))
y = float(input("What's y" ))

z = round(x + y)

print(f"{z:,}")

'''
Output = 
What's x? 999
What's y? 1
1,000
'''

```

## Division

There is no bound on how large an Integer can be but there is a bound on just how precise a floating point value can be.

```
x = float(input("What's x? "))
y = float(input("What's y? "))

z = x / y

print(z)

'''
Output: 
What's x? 2
What's y?
0.6666666666666666
'''

```
Let's not forget how we can round a number with ndigits (specify how many numbers after the decimal)

```
z = round(0.6666666666666666, 2)

print((z))

0.67

```

And we can also use f-strings instead of the round function in this situation:

```

x = 2
y = 3

z = (x / y)

print((f"{z:.2f}"))

'''
Output: 67
'''

```

You use the colon, a decimal point, and the number of decimal points you would like followed by "f" format floats using an f-string.

Again, look this cryptic crap up in the python docs to confirm before using.

[https://docs.python.org/3/reference/lexical_analysis.html#f-strings](https://docs.python.org/3/reference/lexical_analysis.html#f-strings)

You can always use multiple ways to solve the same problem in programming. 


## Defining Functions

You can create custom functions. 
```
def
```

def is short for "define"
Everything that is indented beneath define is going to be part of the function. 
The purpose of using functions is that you can reuse code without having to write it multiple times.

```
def hello()
   print("hello") 

```

You call functions with it's name.

```
def()
   print("hello")

**hello()**

'''
Output: hello
'''

```

Input to a parameter is passes the data through to the function. In the example below the name variable is passed through ("copied") by the word "to".

```
def hello(to):
    print("hello,", to)

name = input("What's your name ")
hello(name)

'''
Output="hello, "
'''

```
You can create a variable within the input parameter. Functions will "print" code from top to bottom. 

Functions can even be called in another file altogether.

```
def hello(to="world"):
    print("hello,", to)

hello()
name = input("What's your name ")
hello(name)

'''
Output: hello, world.
What's your name? Keenan
hello, Keenan
'''

```

You can "call" functions anywhere in the code as long as it is at the bottom from the code where you defined it.

This is an example of what not to do:

```
hello()

   def hello(to="world"):
       print("hello,", to)

'''
Output: ERROR ''hello' is not defined.
'''

```

You should define the top of 

``` 
def main():
   name = input("What's your name? ")
   hello()

main()

```

## Scope

Scope refers to a variable in the context of which you defined it. There are global scopes and local scopes. Global Scopes can be used outside of a function and local scopes can only be used inside of the function. 

Global scope (name variable can be used in both functions)

```
name = print("What's your name? ")


def main():
    hello(name)

def hello(to="world"):
    print("hello,", to)

main()


```
local scope (name variable can only be used in the main function.)

```


def main():
    hello(name)
    name = print("What's your name? ")

def hello(to="world"):
    print("hello,", to)

main()

```

## Return Values

Return is a keyword used to return a value explicitly yourself. 

*Note Always be careful how you indent when using functions.

```

def main():
    x = int(input("What's x? "))
    print("x squared is", square(x))

def square(n):
        return n ** 2

main()

'''
Output:
What's x? 5
x squared is 25
'''

```


### Bonus - The Python Docs

+ https://docs.python.org/3/
+ [Python Documentation - How to read the Python Docs](https://www.youtube.com/watch?v=vYuvEWiffts)

