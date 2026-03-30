**Purpose:** Identify countries by their flags through multiple choice.

**Rules & Behavior:**
* Game consists of a variable number of rounds, specified by the `roundCount` parameter during game start
* Each round shows a flag and asks you to identify the country from 4 multiple-choice options
* Countries are never repeated within a single game session
* Options are shuffled randomly each round
* Score increases by 1 for each correct answer
* Game ends after the specified number of rounds, regardless of score
* Supports region filtering (World, or specific region)
* Country names are automatically translated based on the locale provided during game start
* If no countries are available for the selected region, game cannot start
* Game session is identified by a unique session ID
* API endpoints are used to start game, get questions, submit answers, and get score
* Locale is used to translate country names during game
* Validation is performed on API requests to ensure correct data format
* Errors are handled and returned as JSON responses with relevant error messages
* Game state is reset when a new game is started
* A new round is started after each guess, until the game is complete
* The game checks for completion after each round and ends the game when the specified number of rounds is reached
* Input methods include starting a new game, submitting answers, and getting the current score
* Validation checks include ensuring the correct data format for API requests and handling errors
* Special features include region filtering, locale support, and automatic country name translation
* Error handling includes returning JSON responses with relevant error messages for invalid requests or game completion
* The game uses a random number generator to select countries and shuffle options for each round
* The `NewRound` function is used to start a new round, and the `MakeGuess` function is used to process a guess and return the result
* The game uses a `State` struct to keep track of the current game state, including the current country, options, score, and total rounds played
* The `Reset` function is used to reset the game state when a new game is started
* The game uses a `GuessResult` struct to represent the result of a guess, including whether the guess was correct, the correct country, and the updated score and total rounds played
* The game uses a `GameError` struct to represent errors that occur during the game, including errors for no countries available and game completion.
