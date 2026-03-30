**Purpose:** Guess whether the next country has a higher or lower value (population or area) than the current country.

**Rules & Behavior:**
* Game logic allows for a variable number of rounds, set by `maxRounds` during game initialization
* Each round compares two countries and asks if the next country has higher or lower population/area
* Comparison type can be set to "population" or "area" (defaults to population) using `SetComparisonType`
* First round randomly selects a starting country from the available countries
* Subsequent rounds use the previous round's "next country" as the new "current country"
* The next country is always different from the current country
* Score increases by 1 for each correct guess
* Game ends after the specified number of rounds or when there are no more countries available
* If guess is invalid (not "higher" or "lower"), an error message is returned but the round continues
* Both countries are revealed after each guess showing their actual values
* Game requires at least 2 countries to be available to start
* Locale is not used in the game logic but is supported in the API for translations
* API supports starting a new game and submitting answers
* Session management is handled by the API, tracking progress and high score
* Errors are handled for game completion, no countries available, and invalid game state
* Game state is resettable using the `Reset` method
* Guess results include validity, correctness, and updated game state
* API responses include session ID, comparison data, score, and high score
* Game can be started with a specified category (population or area) and round count
* Answers can be submitted with a session ID and a guess (higher or lower)
* Game supports multiple categories, including population and area
* Category labels and descriptions are provided for population and area
* Values are formatted for display, with population and area values formatted differently
* Game over condition is met when the specified number of rounds is reached or when there are no more countries available
