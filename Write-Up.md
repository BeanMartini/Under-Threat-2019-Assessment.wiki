# 2019 Programming Assessment

To start with I had to come up with an idea for a game. Seeing as it is to be designed for seven year olds, I thought it would be cool to let them play as a futuristic person and have the thing their dodging be missiles.

## Inputs: 
Player's name, number of lives, click to stop and start game, pressing up, down, left and right arrows to move person up, down, left and right

## Outputs:
Display score, number of lives remaining, players name, missiles moving left to right, and person moving up, down, left and right.

## Variables:
Lives as integer, score as an integer, area as rectangle, person as bitmap

## Processing:
The program needs to move the missiles across the panel from left to right. The program needs to check for collisions between the person and the missiles, and whether the missiles have passed the player and hit the right edge of the screen; then update the score and lives appropriately. If a certain score is reached, the missiles speeds increase. Another timer will be used to animate the missiles, and another to animate the person. The program also needs to check for a keydown event to see whether the up, down, left or right arrow key was pressed, to move the person. There will also be a key up event to allow for smooth movement.

## Pseudocode:

Display the initial screen (or title screen if have time).

Declare the variables to be used.

Display instructions

get a valid player name

get a valid number of lives

once both are entered, grey them out disabling later changes and unlock start button.

When the user clicks ‘Start’, enable timers to start the game.

Repeat

Move missiles across the screen.

Move the player’s character left, right, up or down in response to the arrow keys.

If a missile reaches the right of the screen then
* Place missile back on the left of the screen
* Increase score by 1.
* Display the score.

If a missile hits the player’s character then
* Decrease lives by 1
* Display the score.

If lives reach 0 then display game over screen.

Until user clicks the ‘Quit’ button or game is over.

## Initial Game Design:

![Game design](https://user-images.githubusercontent.com/51724738/59809658-a5857180-9355-11e9-9933-e6d593443b59.PNG)

## Documenting:

The documenting of the creation of my game can be found at the link below.
https://docs.google.com/document/d/1QRvwNNNL1gJ5JDsJed5LYU8rxFYnADEPh_zoLtU9BP0/edit?usp=sharing 