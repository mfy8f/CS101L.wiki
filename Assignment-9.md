Lab Week 10-Dictionaries
Skills Needed to complete this Lab
●Use dictionaries
●Previous skills reading data from a file.
●Read a file with the csv module

Kansas City Police Crime DataThis week you’ll read in a datafile containing crime information for 2019.  You will need to create the functions given below with the function signature given.  Function signature means the definition of the name of the function as well as any parameters and return values.  There will again be a unit test file to assist you.Each one will also show an example in the shell.  Once you write a function you can just hit F5 and then call the function from the shell to test it with different values.You can open the csv files in excel to view it as rows and columns, but make sure you don’t save any changes.  You can also open the file in a text editor to see how it is actually stored character by character.

Your program should only be in the if __name__ == “__main__” section.  Otherwise the unit tests will fail.The program should ask the user for the file, use a try except so if the read_in_file function throws an error you can loop and ask for a filename again.  It should then output the month that has the highest crime rate.  The offense that occurs the most, and then ask for an offense and output a formatted report of the zip code and howmany times that offense occurs in that zip code.  It should use the dictionaries created from the functions already given

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%209/screenshots/lab%209%20pic%201.JPG)
![](https://github.com/mfy8f/CS101L/blob/main/Assignment%209/screenshots/lab%2009%20pic%202.JPG)
![](https://github.com/mfy8f/CS101L/blob/main/Assignment%209/screenshots/lab%209%20pic%20%2003.JPG)

I used all the fucntions besides date. I imported csv for the files. I setup a dict for the months and I set up empty temp lists. I defined the month_from_number function to find the month using the dict. I set up the read function using the with statement to open the file. I appended the values from each value in a for loop. I then closed the file and return the list. create offense dict makes a dict containing the values of offenses and then it returns it. The zip offenses fucntion reads through each line and takes the zip code and value and zips them together into a function. 

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%209/screenshots/lab%209%20output%201.JPG)
![](https://github.com/mfy8f/CS101L/blob/main/Assignment%209/screenshots/lab%209%20output%202.JPG)

Output of the program above