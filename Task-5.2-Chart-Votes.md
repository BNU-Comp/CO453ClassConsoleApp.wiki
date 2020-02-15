# Description
This class will ask the user to vote for any of the UK top ten chart entries
# User Requirements
1. Create a new integer array called votes that will be used to count the votes for each track
2. Now inside the getVotes() method you need to add one to the appropriate vote in the votes array.
There are several ways of doing this. e.g. if the vote was for track 5 then add 1 to votes[4]
(remember arrays start counting from 0)
3. Get the program to repeat for many voters by using a loop inside the run() method
4. Add another method called showVotes() which displays all the vote counts like this:
> MP3 Track Votes
> <br/>==============
> <br/>Track 1 had < > votes
> <br/>Track 2 had < > votes etc.
> <br/>Total Number of Votes : < >
5. Expand the program to work for 10 tracks and add your own favourites to the list.
Check that everything works OK.
6. Use MAX inside the getVotes() method so that it always asks you to vote correctly depending on the
number of tracks e.g. Choose 1 – 10 etc. 
# Use Case Analysis
# Class Diagram
# Screen Shots
# Testing
## Example Test Table
| Test  | Data  | Expected  | Actual  |  Comment |
|---|:-:|:-:|:-:|---|
| Test 1  |  10 |  4000 | 4000 |  ok |
| Test 2  |  20 |  8000 | 8000 |  ok |
| Test 3  | "Derek"  | "He"   | as expected  |  ok |
| Test 4  | "Veena"  | "She"  | as expected  |  ok |