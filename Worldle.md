**Purpose:** Guess the mystery country using a limited number of guesses with feedback hints about continent, population, and area.

**Rules & Behavior:**
* A random country is selected as the target from the list of available countries.
* The game starts with a specified number of rounds, defaulting to 5 if not provided.
* Player makes guesses by typing country names, which are validated on the server-side.
* Each guess provides feedback:
  * Continent/Region: Shows if the guessed country is in the same region as the target.
  * Population: Shows if the target has higher/lower population, with proximity indicators (very_close, close, somewhat_close, far).
  * Area: Shows if the target has higher/lower area, with proximity indicators.
* Proximity is calculated as percentage difference: 
  * ≤10% = very_close, 
  * ≤25% = close, 
  * ≤50% = somewhat_close, 
  * >50% = far.
* Country matching supports locale-aware name matching (common name, official name, translated names, CCA2, CCA3).
* If a guess doesn't match any country, an error is returned.
* Correct answer is only revealed when you guess correctly or when the game ends.
* Game ends immediately upon correct guess or when the round limit is reached.
* Locale is used for country name matching and defaults to English if not provided.
* API requests require a valid session ID and locale for correct functionality.
* The game can be reset to start a new game.
* The number of guesses made is tracked and returned with each guess response.
* The game state can be retrieved at any time using the session ID.
* The game logic instance is created with a list of countries and a maximum number of rounds.
* The game state is updated after each guess, and the current state can be retrieved without revealing the answer.
* Error handling includes cases for no countries available, game already complete, and game not started.
* The compareValue function compares two values and returns feedback, including direction and proximity.
* The calculateProximity function determines how close the guess is to the target value.
* The game uses a session-based system, where each session has a unique ID and is associated with a game logic instance.
* The game logic instance maintains the game state, including the current country, guesses, and round count.
* The game state is returned in the API response, including the session ID, guess count, and game completion status.
* The game supports starting a new game, submitting a guess, and retrieving the game state through API endpoints.
* The game also supports formatting numbers for display, such as population and area.
