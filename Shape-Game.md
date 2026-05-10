**Purpose:** Identify countries by their geographic shape/borders displayed on a map.
**Rules & Behavior:**
* The game consists of a maximum of n rounds, where n is specified during game initialization.
* Each round displays a country's shape (GeoJSON) without labels.
* The player guesses the country name via text input.
* The server validates guesses by matching against country names.
* Countries are randomly selected from an available pool based on the region and geo data availability.
* The score increases by 1 for each correct answer.
* The game ends after n rounds.
* The game supports region filtering (World, Africa, Americas, Asia, Europe, Oceania).
* Only countries with available GeoJSON data are included.
* If a guess doesn't match any country, an error is returned.
* The correct answer is revealed after each guess.
* A new game session is created with a unique session ID.
* Session data is stored in memory.
* API endpoints are available for starting a game, getting a question, submitting an answer, and getting the score.
* The locale defaults to English if not provided.
* Game session data includes the region, score, and total rounds.
* Server-side validation checks for game completion and correct answers.
* Error handling includes cases for no countries available, game completion, and invalid guesses.
* The game logic handles cases where countries are not available for a region.
* The server selects a random country for each round.
* The client-side locale is sent in API requests and defaults to English if not provided.
* The game session ID is generated on game start and used for subsequent API requests.
* The game state is reset when a new region is selected.
* Countries are filtered by region on game start.
* The locale is used for translations on the client-side.
* API requests require a valid session ID.
* Game session data is not persisted across server restarts.
* Game input is validated to ensure it matches a country name.
* Game scoring is based on correct country identification.
* Game completion is determined by the number of rounds played.
* Game questions are generated based on the selected region and available countries.
* Game answers are submitted via API request with the session ID and answer.
* The game score is retrieved via API request with the session ID.
* The game uses a cache to store countries with geo data for each region.
* The cache is populated lazily on the first use.
* The game checks for the availability of geo data for each country before including it in the game.
* The game handles cases where no countries are available for a region.
* The game returns an error if the game is already complete.
* The game returns an error if the game has not started.
* The game uses a mutex to synchronize access to the session data and cache.
