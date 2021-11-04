Weighted Grades

We’re going to work on something that is important to all students, grade weighting.  Our program will allow the user to enter 2 types of grades; Tests and Programs.  Each of our scores is assumed to be out of 100, so we only need the users score.  The tests are 60% of a student’s grade, while the assignments are 40%.  In order to calculate the final score, we multiply the mean score of the tests by 0.6 and add it to the mean of assignments multiplied by 0.4.When we display scores we will also show them the low, high, mean, and standard deviation of their tests and assignments. The mean is the average.  To calculate the mean you would sum all the values and divide by the number of values.  If the values we want a mean for are 5, 8, 4, 9 then the mean is𝑚𝑒𝑎𝑛=(5+8+4+ 9) / 4In this case our mean is 6.5The standard deviation is calculated by taking each value and subtracting the mean, and squaring the value.  Divide the sum of those values by the numbers of values, and take the square root of that result.  Using the example above𝑠𝑡𝑑=√(5−6.5)2+(8−6.5)2+(4−6.5)2+(9−6.5)24Std is 2.06155281...Work on one thing at a time, and build it up slowly as you get each portion working. Some Additional items to think about.
●When entering scores, it must be a valid number (afloat)and cannot be less than zero.  ( we’ll allow scores greater than 100 however )
●If you try to remove a score and it is not in the list of scores, then warn the user that it could not be removed.
●If there are no scores for one of the categories, then you can’t calculate the avg, std, etc.  instead display n/a for those values.

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%208/Screenshots/lab%208%2001.JPG)

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%208/Screenshots/Lab%208%2002.JPG)

For working on the code, this time I added lines inside of the code going through my through process, the tutor said that it would be easier to understand when someone else is looking at the code. They also suggested to not use too many variables and to actually have proper names for them. For the code, there are many functions that do different things, I made a quit function to just call in the main code to quit the game. I made an average function to take the average of the scores. There is a prompt function that just calls on the menu and checks to see if the item is inside of the menu or not. Delete score function just checks if a item is not in the list, if it is then it is deleted using else. I use display results to get the average of the lists that I pass through that function in the main code. Math score is the big function, it takes and runs all the finer details of the math that was needed for the section, and then prints it out formatted. It is only called when display is requested. Scores function gets and appends the item to the list that was chosen. 

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%208/Screenshots/lab%208%20%20output%201.JPG)

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%208/Screenshots/lab%208%20output%202.JPG)

Output from the program. It displays the menu and lets you select which option. It could use better indenting so I will attempt to look into that better for the next lab. 