**Purpose:** Identify countries by their geographic shape/borders displayed on a map.
**Rules & Behavior:**
* Game consists of a maximum of n rounds, where n is specified during game initialization
* Each round displays a country's shape (GeoJSON) without labels
* Player guesses the country name via text input
* Server validates guesses by matching against country names
* Countries are randomly selected from available pool based on region and geo data availability
* Score increases by 1 for each correct answer
* Game ends after n rounds
* Supports region filtering (World, Africa, Americas, Asia, Europe, Oceania)
* Only countries with available GeoJSON data are included
* If a guess doesn't match any country, an error is returned
* Correct answer is revealed after each guess
* New game session is created with a unique session ID
* Session data is stored in memory
* API endpoints are available for starting a game, getting a question, submitting an answer, and getting the score
* Locale defaults to English if not provided
* Game session data includes region, score, total rounds
* Server-side validation checks for game completion and correct answers
* Error handling includes cases for no countries available, game completion, and invalid guesses
* Game logic handles cases where countries are not available for a region
* Server selects a random country for each round
* Client-side locale is sent in API requests and defaults to English if not provided
* Game session ID is generated on game start and used for subsequent API requests
* Game state is reset when a new region is selected
* Countries are filtered by region on game start
* Locale is used for translations on the client-side
* API requests require a valid session ID
* Game session data is not persisted across server restarts
* Game input is validated to ensure it matches a country name
* Game scoring is based on correct country identification
* Game completion is determined by the number of rounds played
* Game questions are generated based on the selected region and available countries
* Game answers are submitted via API request with the session ID and answer
* Game score is retrieved via API request with the session ID
