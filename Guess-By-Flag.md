**Purpose:** Identify countries by their flags through multiple choice.

**Rules & Behavior:**
* Game consists of a variable number of rounds, specified by the `roundCount` parameter during game start
* Each round shows a flag and asks you to identify the country from 4 multiple-choice options
* Countries are never repeated within a single game session
* Options are shuffled randomly each round
* Score increases by 1 for each correct answer
* Game ends after the specified number of rounds, regardless of score
* Supports region filtering (World, or specific region) using the `SetRegion` function
* Country names are automatically translated based on the locale provided during game start
* If no countries are available for the selected region, game cannot start and returns an `ErrNoCountriesAvailable` error
* Game session is identified by a unique session ID
* API endpoints are used to start game, get questions, submit answers, and get score
* Locale is used to translate country names during game
* Validation is performed on API requests to ensure correct data format
* Errors are handled and returned as JSON responses with relevant error messages
* Game state is reset when a new game is started using the `Reset` function
* A new round is started after each guess, until the game is complete
* The game checks for completion after each round and ends the game when the specified number of rounds is reached
* Input methods include starting a new game, submitting answers, and getting the current score
* Validation checks include ensuring the correct data format for API requests and handling errors
* Special features include region filtering, locale support, and automatic country name translation
* Error handling includes returning JSON responses with relevant error messages for invalid requests or game completion
* The game uses a random number generator to select countries and shuffle options for each round
* The game uses a `State` struct to keep track of the current game state, including the current country, options, score, and total rounds played
* The game uses a `GuessResult` struct to represent the result of a guess, including whether the guess was correct, the correct country, and the updated score and total rounds played
* The game handles `ErrNoCountriesAvailable` and `ErrGameComplete` errors
* Game questions are generated based on the filtered countries and the current game session
* Game answers are processed and the result is returned, including whether the answer was correct, the correct country, and the updated score and total rounds played
* The game stores the current question ID and country CCA2 to prevent regeneration of the same question
* The game uses a mutex to synchronize access to the game sessions map
* The game loads countries and country facts data during initialization
* The game seeds the random number generator with the current time during initialization
* The game supports getting the current score using the `GetScore` endpoint
* The game supports submitting answers using the `SubmitAnswer` endpoint
* The game supports starting a new game using the `StartGame` endpoint
* The game supports getting the current question using the `GetQuestion` endpoint
* Game session data is stored in memory and protected by a mutex to prevent concurrent access issues
* API requests are validated to ensure correct data format and error handling is performed for invalid requests
* Game logic is separated into the `Logic` struct and the `FlagGameHandler` struct to handle game state and API requests respectively
* The game uses a `GameError` struct to represent game-specific errors
* The game uses a `GameSession` struct to represent the current game session data
* The game uses a `GameQuestion` struct to represent the current game question data
* The game uses a `GameAnswer` struct to represent the result of a game answer
