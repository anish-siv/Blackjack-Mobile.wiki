## Abstract and Highlevel Usecases


| UC1. Player makes a bet                          |
| ------------------------------------------------- |
| TUCBW: The player selects the desired bet amount and confirms the bet.            |
| TUCEW: The game deals the initial cards to the player and the dealer. |

| UC2. Player hits                          |
| ------------------------------------------------- |
| TUCBW: The player clicks the hit button.           |
| TUCEW: The player receives their next card. |

| UC3. Player pauses game                      |
| -------------------------------------------- |
| TUCBW: The player clicks on the pause button |
| TUCEW: The player closes the pause menu        |

## Usecase text (Expanded) using the two-column format

| UC1. The player makes a bet |
| --- |
| Preconditions: It is the start of the round, and the player has enough money to bet. |

| Actor: Player | System: Blackjack Mobile |
| --- | --- |
| 1 - TUCBW yhe player selects the amount to bet. | 2 - The system validates that the player has enough credits. <br> 2b. The system deducts the bet amount from the player's credits. The system proceeds to the card dealing phase. |
| 3 - Player sees that tier bet is confirmed and they receive their cards. | 4 - Round starts and player it now able to take their actions on their hand. |

| Postconditions: The bet amount is deducted from the player's credits, and the game round is initiated with the player's bet in place. |
| --- | 

| UC2. The player hits |
| --- |
| Preconditions: The game is ongoing, and the first 2 cards have been dealt. |

| Actor: Player | System: Blackjack Mobile |
| --- | --- |
| 1 - TUCBW the player clicks the hit button. | 2 - Game generates a card and gives it to the player<br>2a. If the card makes the players cards total to more than 21 the player loses.<br>2b. Else, return to normal play where the player can choose to hit or stand again. |
| 3 - Player sees<br>3a. loss screen.<br>3b. normal play where they can hit or stand. | 4 - Game continues or ends if player lost. |

| Postconditions: Player has either lost or their running total is updated. |
| --- | 

| UC3. Player pauses game                                           |
| ----------------------------------------------------------------- |
| Preconditions: The game is going on, and it is the player's turn. |

| Actor: Player                                                                                                                                                                     | System: Blackjack Mobile                                                                                                                                                                                                                                                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 - TUCBW the player clicks the pause button                                                                                                                                      | 2 - Blackjack Mobile opens an overlay menu with an advanced settings toggle, a tutorial button, and a resume button.                                                                                                                                                                                    |
| 3 - The player selects a button:<br>3a. The player toggles the advanced settings toggle<br>3b. The player clicks the tutorial button.<br>3c. The player clicks the resume button. | 4a. Blackjack Mobile updates the internal advanced options setting and opens a modal view explaining how to play with multiple hands.<br>4b. Blackjack Mobile opens a modal view with an explanation of game rules and possible actions.<br>4c. Blackjack Mobile closes the overlay and shows the game. |
| 5 - TUCEW the player views the game screen.                                                                                                                                       |                                                                                                                                                                                                                                                                                                         |

| Postconditions: The HUD is updated to reflect any settings changes, and the round resumes. |
| ------------------------------------------------------------------------------------------ |

## Usecase Diagram
![Usecase Diagram](https://github.com/UTDClassroomOrg/assignment1-cse3354-s24-belalE/blob/80619665de7d36195c9c0a05ccfe108351a8549d/UsecaseDiagram.png)

## Requirement usecase traceability matrix table

| Functional Requirement | Usecase |
| ---------------------- | ------- |
| FR1                    | UC1     |
| FR2                    | UC2     |
| FR3                    | UC3    |
| FR4                    | UC2     |
| FR5                    | UC2     |
| FR6                    | UC2    |
| FR7                    | UC2     |
| FR8                    | UC2     |
| FR9                    | UC1     |
| FR10                    | UC1     |


***



