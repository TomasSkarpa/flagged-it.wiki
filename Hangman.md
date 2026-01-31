# Hangman

**Purpose:** Guess country names letter by letter before running out of wrong guesses.

**Rules & Behavior:**

- Game consists of 5 rounds
- Each round selects a random country name (converted to uppercase)
- Player guesses letters one at a time
- All instances of a correctly guessed letter are revealed in the word
- Spaces in country names are automatically shown (not hidden)
- Maximum of 6 wrong guesses per round
- If you guess a letter that was already guessed, an error is returned
- Round ends when: word is completely guessed (win) OR 6 wrong guesses are made (loss)
- Score increases by 1 only if you complete the word before running out of guesses
- Total rounds increase regardless of win or loss
- The correct country name is only revealed when the round ends (win or lose)
- Game ends after 5 rounds total
- Letters are case-insensitive (converted to uppercase for matching)
