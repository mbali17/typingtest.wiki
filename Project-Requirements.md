This page list all the requirements obtained from the client under various sections. These requirements would be used to create user stories and as a reference document for any change in the requirements going forward.
# General.
R1. The typing test begins only when the user begins to type.

R2. Results like WPM (Words per minute),CPM (clicks per minute), Accuracy and changes occur every second.

R3. During the test 

     R3.1 Initially all the text is white in color

     R3.1 the active word or the current word is highlighted in green. 

     R3.2 Every correct character typed is colored blue.

     R3.3 Every wrong Character is colored Red.

     R3.4 If the word is not typed it remains white.

R4. Pressing the Enter key or space bar 

     R4.1 Moves the cursor to the next word, make it active and display it in the middle 

     R4.2 scroll the page to display more text.

R5. Pressing the Re-start button relaunches the test.

# Time

R1. On load of the page the remaining time is set to the total time for the test.

R2. Total time is a configurable parameter. there must be an interface to enter the total time for the test.

R3. During the test the time remaining decrements by one second until the end of the test. 

R4. At the end of the test a message is displayed with an input box to enter the name to generate certificate for the test taken.If the name is not entered then we need to display an error message.

# Certificate.

R1. The Certificate must be generated as PDF

R2. The certificate should show the results like WPM,CPM, Accuracy and level.

R3. The level of the user is decided based on the WPM metric. Beginner (O-40), Intermediate (40-80), Expert (greater than 80).
# calculations

R1. WPM= 60*(number of correct words excluding the current word)/(elapsed time)--> elapsed time= totaltime- crrenttime

R2. CPM = 60*(number of correct characters excluding current word)/(elapsed time)

R3. Accuracy = 100*(Number of correct characters excluding current word)/(Total number of characters excluding current charachter)

R4.Value change = current value-previous value for each metric.

# Test words

R1. The Client provides the list of words to be used 

    R1.1 List1 A string of 1000 words separated by space.

    R1.2 List2 A full text with punctuation and line returns

    R1.3 List3 Another full text with punctuation and line return

R2.The application should provide a way to select one of these lists.

R3 If list1 is used for the test words should be shuffled and randomized, Punctuation and capitalization of the letters need to be handled.
