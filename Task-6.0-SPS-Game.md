# Description
This program plays a computerised version of Stone-Paper-Scissors
# Tasks To Complete
* Change the background and foreground colours to your own choice.
* Modify the program so that all the computer choices are described correctly, instead of "NOT YET
DETERMINED" as above (e.g. The computer chose STONE)
* Get the program to show the result correctly for all possible situations
(e.g. THE COMPUTER WINS or YOU WIN) .. instead of "not yet determined" as above.
* Get the program to draw the computer choice as well as the player choice.* Add a variable for the player name and add code to pick up the name at the start of the program.
* The player name should be used wherever possible e.g
> What is your choice, **Brian**?
> <br />**Brian** picked SCISSORS. The computer picked PAPER
> <br />**Brian** WON!! Because Scissors Cut Paper. 
* Get the program to work for both uppercase and lowercase inputs
e.g. it should work if you choose SCISSORS or scissors or Scissors, etc. 
# Use Case Analysis
# Class Diagram
![SPS Classes](https://user-images.githubusercontent.com/11460300/74923944-87cb4900-53c9-11ea-93dc-de3585948f90.jpg)
![Why does this image not show?](CO453_ClassConsoleApp/images/SPS%20Classes.jpg)
[[https://github.com/BNU-Comp/CO453ClassConsoleApp/blob/master/CO453_ClassConsoleApp/images/SPS%20Classes.jpg]]
# Screen Shots

![Distance to Miles](CO453_ClassConsoleApp/images/DistanceToMiles.jpg)

<img src="CO453_ClassConsoleApp/images/SPS%20Classes.jpg" />

# Testing
## Example Test Table
| Test  | Data  | Expected  | Actual  |  Comment |
|---|:-:|:-:|:-:|:-:|
| Draw  |  Player = Stone, Comp = Stone |  Draw| Draw |  ok |
| Win  |  Player = Stone, Comp = Scissors |  Player wins | Player wins |  ok |
# Success
What works, what could be improved, what does not work