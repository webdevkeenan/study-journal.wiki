# Link To CS50P - Conditionals Video

https://www.youtube.com/watch?v=_b6NgY_pMdw&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=4

# Conditionals 


## Python Assignment Operators

```
>  [Greater than]
>= [Greater or equal to]
<  [Less than]
<= [less than or equal to]
== [Equality]
!= [Not Equal] 
```

## If 

If statements are used to create a Boolean Expression. (True or False) Named after an English mathematician named **George Boole**. 

![George_Boole_color](https://github.com/webdevkeenan/study-journal/assets/42125735/01660cb9-b4e0-4966-9db2-32acb7847c58)

Parenthesis are not necessary when using If statements in python.

```
x = int(input("What's x? "))
y = int(input("What's y? "))

What is x? 2
What is y? 1

if x < y:
    print("x is less than y")

'''
output: x is less than y
'''

```

You can use multiple if statements but it is better to use elif so that you do not have to repeat writing code.

## elif

Otherwise known as "Else If". This keyword allows us to ask a question that takes into account whether the previous question had a true or false answer to ask fewer questions once we get back a true answer..

```
x = int(input("What's x? "))
y = int(input("What's y? "))

if x < y: 
    print("x is less than y")
elif x > y:
    print("x is greater than y")
elif x == y:
    print("x is equal to y")


```

elif is especially important for writing better code in larger programs. You also make each statement mutually exclusive.

## else

We don't need to provide an answer to the final statement because logically if each previous condition (if/elif) = false. than the final statement will be true.

```
x = int(input("What's x? "))
y = int(input("What's y? "))

if x < y: 
    print("x is less than y")
elif x > y:
    print("x is greater than y")
else:
    print("x is equal to y")



```

## or

Gives you the option to create a boolean expression between 2 statements. (This will help you write even less code.)

```
x = int(input("What's x? "))
y = int(input("What's y? "))

if x < y or x > y: 
    print("x is not equal to y")
else:
    print("x is = to y")



```

**Alternatively you could use:**

```
x = int(input("What's x? "))
y = int(input("what's y? "))

if x != y:
    print("x is not equal to y")

```
## Indentation, Colons

Colons and Indentation are necessary for functions and Conditional statements.

## and 

```
score = int(input("Score: "))

if score >= 90 and score <= 100:
   print("Grade: A")
elif score >= 80 and score < 90:
   print("Grade: B")
elif score >= 70 and score < 80:
    print("Grade: C")
elif score >= 60 and score < 70
    print("Grade: D")
else: 
    print("Grade: F")



```

Alternatively we can also do:

```

score = int(input("Score: "))

if score <= 90 and score <= 100:
   print("Grade: A")
elif score <= 80 and score < 90:
   print("Grade: B")
elif score <= 70 and score < 80:
    print("Grade: C")
elif score <= 60 and score < 70
    print("Grade: D")
else: 
    print("Grade: F")




```

With Python doing removing the "and" alsos yield the same result.

```

score = int(input("Score: "))

if score <= 90 score <= 100:
   print("Grade: A")
elif score <= 80 score < 90:
   print("Grade: B")
elif score <= 70 score < 80:
    print("Grade: C")
elif score <= 60 score < 70
    print("Grade: D")
 else: 
    print("Grade: F")


```
There are multiple ways to solve the right problem. But it's best to keep your code succinct. 
The example below the best way to tighten up the above code:

```

score = int(input("Score: "))

if score <= 100:
   print("Grade: A")
elif score >= 90:
   print("Grade: B")
elif score >= 80:
    print("Grade: C")
elif score >= 70
    print("Grade: D")
else: 
    print("Grade: F")

```

## Bugs

Bugs are typically poorly written computer code..

In the example below If you do not make each condition mutually exclusive than the program will return unintended results. Logically everyone of these questions will be asked.

```
score = int(input("Score: "))

if score <= 100:
   print("Grade: A")
if score >= 90:
   print("Grade: B")
if score >= 80:
    print("Grade: C")
if score >= 70
    print("Grade: D")
if score >= 60: 
    print("Grade: F")
'''
Score: 95
Output: 
Grade  A
Grade: B
Grade: C
Grade: D
Grade: F
'''


```

## Modulo 

The Modulo Operator is used to calculate the "modulus". Otherwise known as the remainder of division. 
The % symbol is used as the modulo operator in programming.

```
if x % 2 == 0:
    print("Even")
else: 
    print("Odd")

```

We can use a function to apply this reuse the code above throughout the program.

## Boolean

A bool must be true or false. This is very important to learn in functions. [True] and [False] are keywords.

```
def main():
    x = int(input("What's x "))
    y = int(input("What's y "))
    if is_even(x):
        print("Even")
    else: 
        print("Odd")
 
def is_even(n):
    if n % 2 == 0:
        return: True
    
  
main()

```

## Pythonic Expressions

This relates to features that maybe only python has but not other languages. In the Python community of programs it is better to use Python exclusive features. In the example above (The Modulo Function) You can use Python to make the function more compact. You can write the def is_even(n) function to reduce the number of lines to 1 and make it even more readable.

```
def main():
    x = int(input("What's x "))
    y = int(input("What's y "))
    if is_even(x):
        print("Even")
    else: 
        print("Odd")
 
def is_even(n):
    return True if n % 2 == 0 else False
    
  
main()

```

Another example of a Pythonic Expression using the code above:

```
def main():
    x = int(input("What's x "))
    y = int(input("What's y "))
    if is_even(x):
        print("Even")
    else: 
        print("Odd")
 
def is_even(n):
    return (n % 2 == 0)
    
  
main()


```

## match 

match is similar to switch switch statements. It uses the case keyword. This is a great way to make if/else statements clearer to understand. (Well, at least in my opinion)

IF/ELIF

```

name = input("What's your name? ")

if name == "Harry":
    print("Gryffindor")
elif name == "Hermione": 
    print("Gryffindor")
elif  == "Ron":
    print("Gryffindor")
elif name == "Draco"
    print("Slytherin")
else: 
    print("Who?")


```

OR

```

name = input("What's your name? ")

if name == "Harry" or name == elif name == "Hermione" or name == ""Ron": 
    print("Gryffindor")
elif name == "Draco"
    print("Slytherin")
else: 
    print("Who?")


```
MATCH

You use case_: as an else statement when using match.

```
name = input("What's your name? ")

match name:
    case "Harry":
        print("Gryffindor")
    case "Hermione":
        print("Gryffindor")
    case "Ron":
        print("Gryffindor")
    case "Draco"
        print("Slytherin")
    case _:
        print("Who?")

```
Additionally you can use | as an or statement when using match.

```
name = input("What's your name? ")

match name:
    case "Harry" | "Hermione" | "Ron" :
        print("Gryffindor")
    case "Draco"
        print("Slytherin")
    case _:
        print("Who?")
```

