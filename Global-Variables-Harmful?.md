Similar to the **goto** statement the addition of global variables (variables used and modified over a large volume of code) 
can make it hard to understand the process occurring at any one given point in time. Humans are better at identifying relations with static objects as oppose to "dynamically evolving ones"[1]. So a variable which is changed in multiple functions can obscure ones code. Something to keep in mind when writing code.

Based on my previous experience in C++ and C# programming I would say that I don't think that global variables should be considered harmful. It depends entirely on what you are using them for but some things can only really be done through the use of global variables. They are also very useful for storing constants and the one of the few ways of storing values that are accessible to every module of the program.





[1]W. Wulf, Mary Shaw, “Global variable considered harmful”, ACM SIGPLAN Notices, Volume 8 Issue 2, February 1973, Pages 28 - 34 
