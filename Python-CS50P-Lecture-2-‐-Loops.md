# Link to CS50P - Loops Video

https://www.youtube.com/watch?v=-7xg8pGcP6w&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=5

# Loops

Loops is an ability in Python (and a lot of other programming languages like JavaScript) to execute a task over and over again.

![Screenshot from 2023-10-02 18-28-27](https://github.com/webdevkeenan/study-journal/assets/42125735/9dc6ba74-afe2-43d3-940d-f26b350234b3)


### Cat.py


![Screenshot from 2023-10-02 18-04-37](https://github.com/webdevkeenan/study-journal/assets/42125735/a754b1d7-0253-4330-8f69-5fd693a0b93b)


You want to avoid having to write the same code over and over again.

```

print("meow")
print("meow")
print("meow")

```
What If you wanted to print "meow" a 100 times? What happens If you want to change the output to "Woof"? You would have to replace print("meow") with print("Woof") 100 times. How do we avoid that?Y With loops.

## while

A keyword in Python that allows the programmer to express a loop. (Repeat tasks)
While is a Boolean expression. It allows the program to check If the number of repeated tasks is true or false. Example: The programmer inputs the task to repeat 100 times. The while keyword will check If the number of tasks ran are 100. If it is <= 100. The while loop will return true. If it is > than 101. The while loop will return False and end.

```
i = 3
while i != 0:
    print("meow")
    i = i -1

'''
Terminal Output:

meow
meow
meow
'''

```
To break down what this code means further with pseudo code"

```
# initialize a variable with the number of times that you would like to run a task.
i = 3
# Use the while keyword to run checks until i = 0.
while i != 0:
# run task
    print("meow")
# tell while keyword to check to check if i = 0. If false i will continue to subtract 1 until true.
    i = i -1
'''
Terminal Output:

meow
meow
meow
'''

```
It's also possible to reverse your code to count up instead of counting down.

```

i = 1
while i <= 4:
    print("meow")
    i = i + 1

'''
Terminal Output:
meow
meow
meow
meow
'''

```

Remember this:

```
# Initialize i variable as 1.
i = 1
# While i is less than or = to 4. 
 while i <= 4:
# run task.
     print("meow")
# i on the right side will update the variable by 1 until i = 4. Than it will evaluate as true and stop.
        i = i + 1

'''
Terminal Output:
meow
meow
meow
meow
'''

```

Programmers tend to count from 0. It is important to adopt this practice.  When starting from 0. You must update the assignment operator by removing the = sign. If you are counting down you would change the operating to greater than. (Along with subtracting 1 from i).

```
i = 0
while i < 4:
    print("meow")
    i = i + 1
'''
Terminal Output:
"meow"
"meow"
"meow"
"meow"
'''

```

It's possible to increment i by pushing the arithmetic and assignment operators together. ++ is not used with Python like it is in other programming languages. (JavaScript is an example.) Implementing a program this way is the best way to do it. Because you are making the same mistake of having to type in the numbers. So why not just execute print("meow") 100 times?

```
'''
i = 0
while i < 3:
    print("meow")
    i += 1


# Terminal Output:
"meow"
"meow"
"meow"
'''

```

## for 

A for loop simplifies a loop with a list.

```
for i in [0,1,2]:
    print("meow")

'''
Terminal Output:
meow
meow
meow

'''

```

Instead this is a more effective way to use the range method. You use the number of values that you want within the parenthesis. Since you do not need to use a variable you can use for _ (underscore) in place of a variable. 

```
# PLEASE DON'T EXECUTE ME IN THE TERMINAL. I AM JUST AN EXAMPLE.
for _ in range(10000000):
    print("meow")

'''
Terminal Output: 
meow
meow
meow

'''

```
You can take things a step further by  doing:

```
print("meow" * 3)

'''
Terminal Output: 
meowmeowmeow

'''

```

However this will result in unintended results. We can use a line break to create this. \n

```
print("meow\n" * 3)

'''
Terminal Output:
meow
meow
meow

'''

```

But this creates a blank line. We are finally at the correct method. We can use the end=" " parameter to avoid creating a new space.

```
print("meow\n" * 3, end=""

'''
Terminal Output: 
meow
meow
meow
'''

```
This is cool and pythonic but less readable than using a for loop with the range method.

## Validating input

When you want to get user input that matches a certain expectation you have (ex: when it's all positive or all negative.)

In the example below the True keyword is used to validate the user input against the condition that is set. If the number that the user inputs is greater than 0 we can use the break keyword to end the program.

We can also use for _ in range(n) to execute an action the number of times that the user would like.

```
while True:
    n = int(input("What's n? "))
    if n > 0:
        break

for _ in range(n):
    print("meow")

 

```

Here's an example of creating a function to validate user input with loops:

```

def main(): 
    number = get_number()
    meow(number)

def get_number():
    while True:
        n = int(input("What's n? "))
        if n > 0:
            break
    return n   

def meow(n):
    for _ in range(n):
        print("meow")



main()

```

## Iteration With Lists


![Screenshot from 2023-10-04 17-00-58](https://github.com/webdevkeenan/study-journal/assets/42125735/06dfe883-05af-43f2-a600-34fcd7d609f3)


Lists can be used to store multiple values in 1 variable. Similar to an Array but also VERY different.
The items in a list indexed starting with [0].

```
students = ["Hermione", "Harry", "Ron"]

print(students[0])

'''
Terminal Output: 
Hermione

'''

```

We can also use a **for** loop to count from 0 to 1 to 2. You can also use python to iterate (repeat)
Ex: We need to create a variable (that makes sense) to call all "students" within a list with the print function. You do not need to manually initialize the variable. Python will take care of it.

```
# Create a list.
students = ["Hermione", "Harry", "Ron"]

# Create a variable in a for loop. Student will be assigned to the first thing in the list ("Hermione") than it will be assigned to the 2nd thing in the list and the next time it will be assigned to the 3rd item in the list and so on.

for student in students:
    print(student)
'''
Terminal Output: 
Hermione
Harry
Ron

'''


```

## len

Also known as "length". We can use the length method to find out the length of a list. 
We can use a for loop, the range method, and len method.

```
# create a list.

superheroes = ["Batman", "Spider-Man", "The Punisher"]

# We use the range method to return the number of items in a list. The lens method is used to automatically return (and count) the number of items in a list.

for i in range(len(superheroes)):
# determine the starting list item and start from the number you have entered. (i + 2 will start counting at 2. Probably not a good idea to do this.)
    print(i + 1, superheroes[i])



```

## Dictionaries

Or dict. And this was pronounced exactly as I thought it would be pronounced. Anyway A DICTionary is a data structure that allows you to associate one value with another. A key and a value. (Words and definitions.)

![Screenshot from 2023-10-05 15-42-11](https://github.com/webdevkeenan/study-journal/assets/42125735/696630e7-f795-4f8f-8d88-ae44cbae22b3)

Here are 2 readable ways to write dictionaries:

```

# Keys and values. Left and right.

students = {"Hermione": "Gryffindor", "Harry": "Gryffindor", "Ron": "Gryffindor", "Draco": "Slytherin"}

students = {
    "Hermione": "Gryffindor", 
    "Harry": "Gryffindor", 
    "Ron": "Gryffindor", 
    "Draco": "Slytherin",
}

print(students["Hermione"])

'''
Terminal Output: 
Gryffindor
'''

```

To call our keys and values much quicker we can use:

```
# Create a dictionary. Add keys and values with : 

students = {
    "Hermione": "Gryffindor", 
    "Harry": "Gryffindor", 
    "Ron": "Gryffindor", 
    "Draco": "Slytherin",
}

# Use a for loop and return or print the data with the for loop variable, the dictionary variable, the for loop variable in brackets, and a separator with a comma.



for student in students:
    print(student, students[student], sep=",")


```
Remember the for loop checks and iterates over the keys and values instead of index numbers.



## Lists Of Dictionaries

But what If we have MORE data? How do we deal with that? We use a dictionary within a list.

```
# Create a list. [ ] 
# Provide a key with a value separated with a colon. use a comma to separate a key and value from another key and value. End with the dictionary with another comma to use multiple dictionaries.
students = [
    {"name": "Hermione", "house": "Gryffindor", "patronous": "Otter"},
    {"name": "Harry", "house": "Gryffindor", "patronous": "Otter"},
    {"name": "Ron", "house": "Gryffindor", "patronous": "Stag"},
    {"name": "Ron", "house": "Gryffindor", "patronous": "Jack Russell Terrier"},
    {"name": "Draco", "house": "Gryyfindor", "patronous": None}
]

# We can use a for loop to iterate the keys and values. The sep=", " (Don't forget the space!) Is used to provide commas between the key and value when printed.

for student in students:
    print(student["name"], student["house"], student["patronous"], sep=", ")

'''
Terminal Output:
for student in students:
    print(student["name"], student["house"], student["patronous"], sep=", ")


'''


```

### Abstraction 

Abstraction is the simplification of a more complicated idea. (We used this concept in scratch Keenan!)
Here is an example of abstraction:

```
def main():
    print_column(3)

def print_column(height):
    for _ in range(height):
        print("#")


main()

'''

Terminal Output:
#
#
#


'''




```

Here's another way to accomplish the same results with a line break and end=""

```

def main():
    print_column(3)

def print_column(height):
    print("#\n" * height, end="")

main()

'''
Terminal Output:
#
#
#
'''

```

Before we let this one go, here is yet another example but giving the output a horizontal row instead of a vertical one.

```

def main():
    print_row(4)

def print_row(width):
    print("?" * width)

main()

'''
Terminal Output:
????

'''

```

## Nested Loops



```

def main():
    print_square(3)

def print_square(size):
    # For each row in square
    for i in range(size):

        # For each brick in row
        for j in range(size):

            # Print brick
            print("#", end="")

# When you call print with no arguments all you get is a line break.
        print()
 
'''
Terminal Output:
###
###
###

'''


```


A less complicated way to perform this same loop is:

```

def main():
    print_square(3)

def print_square(size):
    for i in range(size):
            print("#" * size)

   

main()

'''

Terminal Output:
###
###
###



```

Here's a way to use abstraction to make the above nested loops examples a bit less complicated.

```
def main():
    print_square(3)

def print_square(size):
    for i in range(size):
            print_row(size)

def print_row(width):
    print("#" * width)


   

main()

'''

Terminal Output:
###
###
###

'''

```