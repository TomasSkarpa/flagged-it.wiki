**Purpose:** Guess country names letter by letter before running out of wrong guesses.

**Rules & Behavior:**
* The game consists of a maximum of rounds, determined by the `roundCount` parameter.
* Each round selects a random country name from the provided list, converted to uppercase.
* The player guesses letters one at a time.
* All instances of a correctly guessed letter are revealed in the word.
* Spaces in country names are automatically shown (not hidden).
* The maximum number of wrong guesses per round is 6.
* If a letter that was already guessed is submitted, an error is returned.
* A round ends when: 
  * The word is completely guessed (win)
  * 6 wrong guesses are made (loss)
* The score increases by 1 only if the word is completed before running out of guesses.
* The total rounds increase regardless of win or loss.
* The correct country name is only revealed when the round ends (win or lose).
* The game ends when the maximum number of rounds is reached.
* Letters are case-insensitive (converted to uppercase for matching).
* The game state can be reset to its initial state using the `Reset` method.
* The `GetState` method returns the current game state, without revealing the answer until the game ends.
* The `MakeGuess` method processes a letter guess, returning a `GuessResult` object with information about the guess.
* The `NewRound` method starts a new round, selecting a random country name and resetting the game state.
* The `NewLogic` method creates a new hangman game logic instance, with a specified list of countries and a maximum number of rounds.
* The game validates user input, checking for already guessed letters and invalid guesses.
* The game handles errors, such as no countries available (`ErrNoCountriesAvailable`) or game completion (`ErrGameComplete`).
* The game maintains a state, including the current word, guessed word, guessed letters, wrong guesses, score, and total rounds.
* The game supports multiple locales, with country names translated accordingly.
* The game does not have region filtering or difficulty modes.
* The game uses a client-side hangman game logic class, which mirrors the server-side logic.
* The game uses a server-side validation for guesses, checking if the letter is in the word and if it was already guessed.
* The game returns a `GuessResult` object with information about the guess, including whether the guess is valid, if the letter is in the word, and the updated game state.
