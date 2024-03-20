### Functional Requirements:
| FR | Description | Priority (1-5): |
| ---- | ---| --- |
| FR1. | Blackjack Mobile shall accurately simulate the use of a shuffled, 52 card deck as cards are dealt out of it over the course of gameplay. | 2 |
| FR2. | Blackjack Mobile shall allow the player, during their turn, to: "Hit" (receive another card), "Stand" (end turn), "Split" (Play two simultaneous hands when they are dealt two cards of the same value), and "Double Down" (). | 1 |
| FR3. | Blackjack Mobile shall allow the player to access the pause menu at any time to access the tutorial and return to the main menu. | 5 |
| FR4. | Blackjack Mobile shall present the player with possible actions only when they are available to be performed and it is their turn. | 3 |
| FR5. | Blackjack Mobile shall present the player with basic actions in larger font size than advanced actions. | 4 |
| FR6. | The Blackjack game must determine the compensation once the round is completed |  |
| FR7. | The Blackjack game must offer a user interface that displays the current hand, total points, and available actions for the player. |  |
| FR8. |  |  |
| FR9. |  |  |
| FR10. |  |  |


### Non-functional Requirements:
| NFR | Description | Clarification | Operationalization |
| ----- | --- | --- | --- |
| NFR1. | Blackjack Mobile shall have a beginner-friendly interface to provide playability to new players. | Beginner-friendly user-interface characteristics: clear instructions/tutorial that are easily accessible, hidden UI elements that only appear when their corresponding player action options can be performed, simplistic controls with basic actions emphasized over more advanced options. | FR3, FR4, FR5 |
| NFR2 | Blackjack Mobile shall provide the experienced player with the same actions available in a live game at a real casino. | The basic actions of "Hit" and "Stand" should be available alongside the advanced actions of "Split" and "Double Down" to ensure enough variety of gameplay possibilities to hold the user's interest. | FR2 |
| NFR3 | Blackjack must provide clear and informative messages to guide players during gameplay. | Attributes that make the messages clear: providing relevant context to the game state, indicating the specific action taken, using language appropriate for the target audience.| FR3| 
| NFR4 |  | FR ... |
| NFR5 |  | FR ... |

### Constraints:
* C1. Blackjack Mobile shall follow the ruleset of the standard Blackjack game found in most casinos.
* C2. Blackjack Mobile shall be developed using the Java programming language and within the Greenfoot framework.
* C3. Blackjack Mobile shall be developed within a week.
* C4. Blackjack Mobile must follow object-oriented principles, including encapsulation, inheritance, polymorphism, and abstraction.
* C5. Blackjack Mobile must be developed using proper object-oriented analysis and design (OOAD) techniques, including identifying classes, relationships, and behaviors.
* C6. Blackjack Mobile must be developed by a team of five developers new to Greenfoot and object-oriented analysis and design techniques and will learn them during the process.