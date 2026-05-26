**Purpose:** Guess whether the next country has a higher or lower value (population or area) than the current country.

**Rules & Behavior:**
* The game is played for a variable number of rounds, set by `maxRounds` during game initialization.
* Each round compares two countries and asks if the next country has higher or lower population/area.
* The comparison type can be set to "population" or "area" (defaults to population).
* The first round randomly selects a starting country from the available countries.
* Subsequent rounds use the previous round's "next country" as the new "current country".
* The next country is always different from the current country.
* The score increases by 1 for each correct guess.
* The game ends after the specified number of rounds or when there are no more countries available.
* If a guess is invalid (not "higher" or "lower"), an error message is returned but the round continues.
* Both countries are revealed after each guess, showing their actual values.
* The game requires at least 2 countries to be available to start.
* Errors are handled for game completion, no countries available, and invalid game state.
* The game state is resettable.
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
* The game validates the guess and updates the game state accordingly on the server-side.
* A session ID is generated for each game and used to track progress.
* The game supports continent-based comparisons, in addition to population and area.
* The API handles invalid requests and returns error messages accordingly.
