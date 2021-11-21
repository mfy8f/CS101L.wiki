Lab Week 13 -ClassesSkills Needed to complete this Lab ( You may not use all of these skills )●Create and use classesClockWe’ll use our skills to create a clock class that can keeptrack of hours, minutes and seconds.   The you should be able to create an instance with values for hour, minutes and seconds.  You’ll want to make a new class with a __ini__ method.  You’ll want to set the attributes for hour, minute, and second in the init.

__str__ methodCreate a string override method so that the hour, minute, seconds output with a nice 24 hour format style.  It should output as 02:10:15 for the example above.  In order to output leading zeros you can use .format like below.

Adding to our clock example tick method.Create a tick() method for the clock.  When tick gets called, it should increment the # of seconds.  If the number of seconds is 60 or over, then then we increment the number of minutes, and set secondsto 0.  If the number of minutes gets set to 60 or over, then we increment the hours.

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%2011/Screenshots/Lab%2011%20code%201.JPG)

For this I followed the instructions and set up two functions inside of the class. I named the class clock and passed 3 parameters to it. I set those to equal to self. I used if statements and tied them to 60 seconds for the minutes and seconds. For every second i used time.sleep(1) to count a second. Every second it added to the second count and the if statements cause the overflow to tick over to the minute then hour counts. I used f formatting to format in place. I imported time to allow the pausing for a second to sound the seconds in the program. 

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%2011/Screenshots/Lab%2011%20output%201.JPG)

output of program below