Similar to the **goto** statement the addition of global variables (variables used and modified over a large volume of code) 
can make it hard to understand the process occurring at any one given point in time. Humans are better at identifying relations with static objects as oppose to "dynamically evolving ones"[1]. So a variable which is changed in multiple functions can obscure ones code. Something to keep in mind when writing code.

It could be argued that it depends on what you are using them for, some things can only really be done through the use of global variables. They are also very useful for storing constants and the one of the few ways of storing values that are accessible to every module of the program.

In a large program where there are multiple files, global variables will not be used as much. Variables will instead be passed to other methods and classes and returned to the main class that runs the program. This will help keep code concise and make it easier to understand for other programmers reading the code. Using a lot of global variables in one class makes it more difficult for other programmers to read as there are many more variables for the programmer to read which they don't necessarily need for whatever changes they need to make. 




[1]W. Wulf, Mary Shaw, “Global variable considered harmful”, ACM SIGPLAN Notices, Volume 8 Issue 2, February 1973, Pages 28 - 34 
