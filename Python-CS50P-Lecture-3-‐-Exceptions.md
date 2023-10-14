# Link to CS50P - Exceptions Video

https://cs50.harvard.edu/python/2022/weeks/3/


# Exceptions

Exceptions refer to problems in your code that the programmer must solve. 


## SyntaxError

A syntax error is a problem with the code that you have typed. These problems must be found and corrected by the user for code to work properly.

"Unterminated string literal refers to starting a process but not "stopping" it. We did not terminate it.


![Screenshot from 2023-10-13 14-49-24](https://github.com/webdevkeenan/study-journal/assets/42125735/0d369008-dff3-4f57-bf31-e89d03952477)

## ValueError

ValueError: invalid literal for int() with base 10: 'bob'

OR

The value that the user typed for the integer function with base 10 (decimal that python uses) is the wrong data type. 'bob' = str

(Literal refers to a value that the user has typed in. str/int)


![Screenshot from 2023-10-13 14-57-16](https://github.com/webdevkeenan/study-journal/assets/42125735/f7f070ab-77e7-4e04-9ae0-5fb53fa1a7d5)


## try, except

If you want to "try" to do something in Python you can check to see If something in your code goes wrong "except" if something goes wrong you can do something else instead. In the example below we are using try to run the code. If the user inputs in a data type that is not used by int() such as str then except ValueError will catch the error and run the code you specify instead.

![Screenshot from 2023-10-13 23-36-53](https://github.com/webdevkeenan/study-journal/assets/42125735/536966ea-3942-40ab-b242-4af32625ed67)

![Screenshot from 2023-10-13 23-36-37](https://github.com/webdevkeenan/study-journal/assets/42125735/1b18f68c-738d-4078-9a3c-c9015c39f9e2)

There is a way to do a catch all version of except but this is bad practice because you will be unable to tell what bugs there are in your code.


## NameError

Name error refers to the code that you write. That you are doing something that the code is incapable of doing. In the example below the print() function cannot execute because the error exists on the int() function. The x variable is never defined and thus the rest of the code will not run.

![Screenshot from 2023-10-13 23-50-30](https://github.com/webdevkeenan/study-journal/assets/42125735/d5ac5148-a88f-4207-ad42-b46d16888792)


![Screenshot from 2023-10-13 23-50-15](https://github.com/webdevkeenan/study-journal/assets/42125735/ae950828-cbc1-467e-808c-1a7005e06843)


## else

The keyword else is also used in handling exceptions. It is applied in a similar way to how it is used in a conditional statement. else is only executed if you use the try keyword and succeeded. If you do not use the else keyword and leave the print statement at the bottom then the code will be seen as mutually exclusive and therefore not run properly.

![Screenshot from 2023-10-13 23-55-52](https://github.com/webdevkeenan/study-journal/assets/42125735/3fcd1a49-8604-4c92-a19d-9a3f919317b9)

![Screenshot from 2023-10-13 23-56-03](https://github.com/webdevkeenan/study-journal/assets/42125735/69c2cacc-401f-4e48-a2cd-72f980211b78)

## Reprompting, break

We can induce an infinite loop with the while keyword to prompt the user to keep inputting answers until the correct value is entered. We can use the break keyword to break the loop when the correct condition is fulfilled. 

![Screenshot from 2023-10-14 00-10-11](https://github.com/webdevkeenan/study-journal/assets/42125735/43390d98-c7f3-4fd7-be73-a8e86784573e)

The break keyword can be used in a loop, a conditional, and a try. Break can also be applied earlier after the code is successfully run and the except keyword will handle the error until the correct data type is entered.

![Screenshot from 2023-10-14 00-15-37](https://github.com/webdevkeenan/study-journal/assets/42125735/5706d5e2-db3b-461c-93d7-f3516b76c3c3)


## get_int

Don't forget that you can abstract try, else, ValueError to test your code.

![Screenshot from 2023-10-14 09-07-14](https://github.com/webdevkeenan/study-journal/assets/42125735/37983df3-4146-465b-b335-82e516b54925)

In the example above you don't need to use break. Break is used to break out of loops and return not only breaks out of a loop it returns a value. 

The return value can be used in place of a variable and you can avoid using else and break. 

![Screenshot from 2023-10-14 09-11-35](https://github.com/webdevkeenan/study-journal/assets/42125735/61b94c54-464e-4c93-9e90-a45f992866ff)

## pass

The pass keyword is used to catch an error but ignore the error message that is passed to the user. The user will not "know" about the error. In the example below the error messaged is passed and the question "what is x?" is asked again.

![Screenshot from 2023-10-14 09-14-58](https://github.com/webdevkeenan/study-journal/assets/42125735/ba9b8f72-c533-4f66-bf3b-b40d59fa08d8)

* Don't forget: When indenting code underneath a function name (def get_int():) every line of code that is indented is a part of that function!

## Function Arguments

We can make our functions more reusable by passing an argument between the parenthesis in a function. The example below uses a variable called "prompt" to return the value to the main function. "What's x?" can then be edited to ask any question without having to change the get_int function. (As far as asking for a number integer goes.)


![Screenshot from 2023-10-14 09-28-09](https://github.com/webdevkeenan/study-journal/assets/42125735/5f089b19-9a11-4c42-9db6-991850e02916)

