**Purpose:** Guess whether the next country has a higher or lower value (population or area) than the current country.

**Rules & Behavior:**
* The game is played for a variable number of rounds, set by `maxRounds` during game initialization.
* Each round compares two countries and asks if the next country has higher or lower population/area.
* The comparison type can be set to "population" or "area" (defaults to population) using `SetComparisonType`.
* The first round randomly selects a starting country from the available countries.
* Subsequent rounds use the previous round's "next country" as the new "current country".
* The next country is always different from the current country.
* The score increases by 1 for each correct guess.
* The game ends after the specified number of rounds or when there are no more countries available.
* If a guess is invalid (not "higher" or "lower"), an error message is returned but the round continues.
* Both countries are revealed after each guess, showing their actual values.
* The game requires at least 2 countries to be available to start.
* Errors are handled for game completion, no countries available, and invalid game state.
* The game state is resettable using the `Reset` method.
* Guess results include validity, correctness, and updated game state.
* The game can be started with a specified category (population or area) and round count.
* Answers can be submitted with a session ID and a guess (higher or lower).
* The game supports multiple categories, including population and area.
* Values are formatted for display, with population and area values formatted differently.
* Locale support is included in the API for translations.
* The API supports starting a new game and submitting answers.
* Session management is handled by the API, tracking progress and high score.
* The game over condition is met when the specified number of rounds is reached or when there are no more countries available.
* The game uses a random selection of countries for each round.
* The `NewRound` function ensures that the next country is different from the current country.
* The `MakeGuess` function validates the guess and updates the game state accordingly.
* The `GetState` function returns the current game state.
* The game uses a server-side validation for guesses.
* The game has a `HigherLowerSession` to manage the game state and progress.
* The game has a `HigherLowerComparison` to compare two countries.
* The game has a `HigherLowerItem` to represent a country with its value and other information.
* The game has a `HigherLowerCategory` to represent the category of the game (population or area).
* The game supports continents as a category, but it is not implemented in the current version.
* The game has a `ContinentData` to hold continent comparison data.
* The game has a `getContinentData` function to get continent comparison data.
* The game has a `StartGame` function to start a new game.
* The game has a `submitHigherLowerAnswer` function to submit an answer.
* The game has a `formatValue` function to format values for display.
* The game has a `getCategoryLabel` function to get the label of a category.
* The game has a `getCategoryDescription` function to get the description of a category.
