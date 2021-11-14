Word Count
In this Exam you will ask the user for a text file to read.  You’ll want to read all the words and output a count of the words that are used the most.  ( We’ll only be concerned with words that have a length greater than 3 )  
●Don’t forget to remove any punctuation from the beginning and ending of the word.    In the previous sentence word should be counted once.  Not word followed by a period.
●Output the top 10 words that are used most.    With the most frequently used words at the top.  Exclude all words that are 3 characters or less.
●Output the number words that appear only once. ( How many words are only used once ) ( Only words more than 3 characters )
●Output how many unique words there are. ( Only words more than 3 characters )
●Recover gracefully from the user providing an invalid file.
●You may not finish it all, but work out as much as you can in an orderly manner.  Plan your time efficiently

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%2010/screenshot/lab%2010%2001.JPG)

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%2010/screenshot/lab%2010%2002.JPG)

I went and defined multiple different functions like we were instructed. get_file function is used to take in put from the user and open the file they try to find it. the try and except is used incase of a faulty input. It also reads and returns the text of the file. Clean_words file takes the file text and deletes the unwanted punctuations and return the list. word count fucntion reads the list and breaks them apart and reads and counts up each work in it. output top ten function outputs the top ten lists. main function is where we call the functions and format the output. 

![](https://github.com/mfy8f/CS101L/blob/main/Assignment%2010/screenshot/lab%2010%20output%201.JPG)

Output of the program. I could not get the program to correctly read the item at once and count up correctly. 

