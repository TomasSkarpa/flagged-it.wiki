**Purpose:** Identify countries by their flags through multiple choice.

**Rules & Behavior:**

* Game consists of 10 rounds
* Each round shows a flag and asks you to identify the country from 4 multiple-choice options
* Countries are never repeated within a single game session
* Options are shuffled randomly each round
* Score increases by 1 for each correct answer
* Game ends after 10 rounds regardless of score
* Supports region filtering (World, or specific region)
* Country names are automatically translated based on the locale provided during game start
* If no countries are available for the selected region, game cannot start
* Game session is identified by a unique session ID
* API endpoints are used to start game, get questions, submit answers, and get score
* Locale is used to translate country names during game
* Validation is performed on API requests to ensure correct data format
* Errors are handled and returned as JSON responses with relevant error messages
