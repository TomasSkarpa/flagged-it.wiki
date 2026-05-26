**Purpose:** Guess countries based on interesting facts about them.

**Rules & Behavior:**
* The game consists of a fixed number of rounds, set by the `roundCount` variable.
* Each round selects a random country that has facts available.
* Facts are displayed one at a time (randomly selected from available facts for that country).
* Player has 3 tries per round to guess the correct country.
* Each wrong guess reduces tries remaining.
* Player can skip a round (counts as using all tries).
* Guess history is maintained showing each guess and the fact that was displayed.
* Score increases by 1 only if you guess correctly within 3 tries.
* Total rounds increase regardless of success or failure.
* If you run out of tries, the correct answer is revealed and the round ends.
* Only countries with facts data are included in the game.
* Country matching supports multiple name formats (common, official, codes, translations).
* The game ends when the total number of rounds reaches the maximum set by the `roundCount` variable.
* Facts are never repeated within the same round.
* The game state can be reset.
* The game logic instance can be created with a custom maximum number of rounds.
* The game supports locale-specific behavior and translations.
* The game has a guess history that stores each guess and the corresponding fact.
* The game has a score that increases when a correct guess is made within the allowed tries.
* The game has a total rounds counter that increases regardless of the outcome of each round.
* The game has a tries left counter that decreases with each wrong guess.
* The game has a current fact that is displayed to the player.
* The game has a current country that is the target of the player's guess.
* The game has a used facts map that keeps track of the facts that have been displayed to the player.
* Empty guesses are not allowed and return an error.
* Guesses are trimmed for whitespace.
* A country's existence is validated on each guess, and invalid countries return an error.
* The game uses a session-based system to manage game state.
* The game can be started with a specified locale and round count.
* The game can be controlled through API endpoints for starting, guessing, skipping, and getting the next round.
* The game defaults to the English locale if no locale is specified.
* The game returns the current game state, including the current fact, tries left, score, and total rounds, after each guess or action.
* The game input method is through API endpoints, specifically `startFactsGame`, `submitGuess`, `skipRound`, and `nextRound`.
* The game validates input data, including locale and round count, and returns errors for invalid input.
* The game handles errors, including game completion, no countries available, no more facts available, and empty guesses.
* The game maintains a session ID to track the game state.
* The game supports multiple API endpoints for different actions, including starting the game, submitting a guess, skipping a round, and getting the next round.
* The game returns a `GuessResponse` object after each guess or action, containing information about the guess, the current game state, and any errors that occurred.
* The game uses a `FactsGameSession` object to store the current game state, including the session ID, current fact, tries left, score, and total rounds.
* The game filters countries by region if specified during game start.
* The game generates a new question for each round, or regenerates the same question if the round has not changed.
* The game uses a random seed to ensure random fact selection.
* The game stores the correct country for each question in the session.
* The game updates the session locale if a new locale is provided during the game.
