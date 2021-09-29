Problem:
The Great and Powerful Flarsheim
You’ll need to use many types of loops for this assignment.  
Some may be nested in others, for instance you may have an outer loop in a game that keeps playing, and an inner loop performing another iterative task.  You’ll want to think and experiment with the best ways to implement.  In this lab, the great prognosticator “Flarsheim”, will let the user choose a number in their head from 1 to 100.  It will then ask the remainder of this number when divided by 3, 5 and 7.  Your program must validate proper input on each.  The remainder when divided by 3 can only be 0, 1 or 2.  The remainders for 5 and 7 are different.  To find what number the user is thinking of just find the number from 1 to 100 that has the same remainder for 3, 5, and 7 and astound them with the result. They are then asked if they want to play again.  The player may enter Y or N only. You can work on this bottom up or top down.  Bottom up means working on individual low level details first.  For instance, possibly write the code to get input for the remainder of 3.  Remember it has to validate that, so the loop should continue to run while the user gives bad input.  Top down means you work on the overall flow first without any details filled in.  Possibly create the outer loop to continue playing, then with successive iterations keep applying more detail.

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%203/Screenshot/Assignment%203%20code.JPG)

So I have set play = True to make the loop true when they want to continue playing.
While play == true the loop would enter each while I set up. 
I used else to break the loop once the user entered an acceptable response for the reminders. 
Using the for loop, cnt in range(0,101) you can test all the integers 0 to 100. 
The if statement: if cnt % 3 == num_3 and cnt % 5 == num_5 and cnt % 7 == num_7: uses and to find the number that equals all the user inputs as remainders and that number is stored as cnt. 
To make the continue Y or N to continue or end. The N response is set to play = False which breaks the top loop of while play == True and ends the program. responding with Y just gives a break that kicks the program out and into the main loop again and setting all the values to zero to play again. 


![](https://github.com/mfy8f/CS101L/blob/main/Assignment%203/Screenshot/Assigment%203%20final%20product.JPG)

The solution is outputting the print lines, while inputting only 3 options the remainders of the number you guess. Num_3 Num_5 Num_7
then after that it asks you to continue, which you can input uppercase or lowercase Y or N and it will cycle with Y or end with N. 

