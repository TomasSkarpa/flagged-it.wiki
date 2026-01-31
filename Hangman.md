**Purpose:** Guess country names letter by letter before running out of wrong guesses.

**Rules & Behavior:**

* Game consists of a variable number of rounds, determined by the `maxRounds` parameter.
* Each round selects a random country name from the provided list, converted to uppercase.
* Player guesses letters one at a time.
* All instances of a correctly guessed letter are revealed in the word.
* Spaces in country names are automatically shown (not hidden).
* Maximum of 6 wrong guesses per round.
* If you guess a letter that was already guessed, an error is returned.
* Round ends when: word is completely guessed (win) OR 6 wrong guesses are made (loss).
* Score increases by 1 only if you complete the word before running out of guesses.
* Total rounds increase regardless of win or loss.
* The correct country name is only revealed when the round ends (win or lose).
* Game ends when the maximum number of rounds is reached.
* Letters are case-insensitive (converted to uppercase for matching).
* The game state is reset after each round.
* The game can be reset to its initial state using the `Reset` method.
* The `GetState` method returns the current game state, without revealing the answer until the game ends.
* The `MakeGuess` method processes a letter guess, returning a `GuessResult` object with information about the guess.
* The `NewRound` method starts a new round, selecting a random country name and resetting the game state.
* The `NewLogic` method creates a new hangman game logic instance, with a specified list of countries and maximum rounds.
