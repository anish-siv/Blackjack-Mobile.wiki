## Abstract and Highlevel Usecases

| UC1. Player makes a move                          |
| ------------------------------------------------- |
| TUCBW: The player selects a bet amount            |
| TUCEW: The player can see his winnings or losses. |

| UC2. Player pauses game                      |
| -------------------------------------------- |
| TUCBW: The player clicks on the pause button |
| TUCEW: The play closes the pause menu        |

## Usecase text (Expanded) using the two-column format

| UC2. Player pauses game                                           |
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
| FR1                    | UC 1    |
| FR2                    | UC 1    |
| FR3                    | UC 1    |
| FR4                    | UC 2    |
| FR5                    | UC 2    |


***

# Anish's Usecase Model

## Abstract and High-level Usecases

**UC1: Place Bet**
   - **High-level Use Case:** This use case involves the player placing a bet before starting a round of Blackjack.
   - **TUCBW:** The player selects the desired bet amount and confirms the bet.
   - **TUCEW:** The game deals the initial cards to the player and the dealer.

**UC2: Make Move**
   - **High-level Use Case:** This use case involves the player making a move during their turn in a round of Blackjack.
   - **TUCBW:** The player evaluates their hand and decides whether to hit, stand, double down, or split.
   - **TUCEW:** The game executes the player's chosen action and proceeds accordingly.

## Expanded Use Case for UC1: Place Bet

| Use Case Name | Place Bet |
|---------------|-----------|
| ID            | UC1       |
| Description   | This use case involves the player placing a bet before starting a round of Blackjack. |
| Actors        | Player    |
| Preconditions | The game is ongoing. It is the player's turn to place a bet. |
| Postconditions| The player's bet is placed, and the game progresses to the next phase. |
| Main Flow     | 1. TUCBW: The player selects the desired bet amount from the available options. |
|               | 2. Player confirms the bet. |
|               | 3. The game deals the initial cards to the player and the dealer. |

## Usecase Diagram

![Usecase Diagram](https://github.com/UTDClassroomOrg/assignment1-cse3354-s24-anish-siv/blob/main/UsecaseDiagram.png)

## Requirement-Use Case Traceability Matrix/Table

| Requirement   | Use Case      |
|---------------|---------------|
| FR1: Player Progress Tracking | UC1: Place Bet |
| FR2: Gameplay Mechanics | UC2: Make Move |

***
