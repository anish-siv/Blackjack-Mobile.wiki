### Functional Requirements:
| FR | Description | Priority (1-5): | Initials |
| ---- | ---| --- | --- |
| FR1. | Blackjack Mobile shall accurately simulate the use of a shuffled, 52 card deck as cards are dealt out of it over the course of gameplay. |  | EM |
| FR2. | Blackjack Mobile shall allow the player, during their turn, to: "Hit" (receive another card), "Stand" (end turn), "Split" (Play two simultaneous hands when they are dealt two cards of the same value), and "Double Down" (). |  |  |
| FR3. | Blackjack Mobile shall allow the player to access the pause menu at any time to access the tutorial and return to the main menu. |  |  |
| FR4. | Blackjack Mobile shall present the player with possible actions only when they are available to be performed and it is their turn. |  | EM |
| FR5. | Blackjack Mobile shall present the player with basic actions in larger font size than advanced actions. |  |  |

### Non-functional Requirements:
| NFR | Description | Clarification | Operationalization | Initials |
| ----- | --- | --- | --- | --- |
| NFR1. | Blackjack Mobile shall have a beginner-friendly interface to provide playability to new players. | Beginner-friendly user-interface characteristics: clear instructions/tutorial that are easily accessible, hidden UI elements that only appear when their corresponding player action options can be performed, simplistic controls with basic actions emphasized over more advanced options. | FR3, FR4, FR5 | EM | 
| NFR2 | Blackjack Mobile shall provide the experienced player with the same actions available in a live game at a real casino. | The basic actions of "Hit" and "Stand" should be available alongside the advanced actions of "Split" and "Double Down" to ensure enough variety of gameplay possibilities to hold the user's interest. | FR2 | EM |

### Constraints:
* C1. Blackjack Mobile shall follow the ruleset of the standard Blackjack game found in most casinos.    EM
* C2. Blackjack Mobile shall be developed within the Greenfoot framework.    EM