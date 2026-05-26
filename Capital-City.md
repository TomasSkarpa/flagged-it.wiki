**Purpose:** Play a capital city guessing game where players identify capitals when given a country name.
**Rules & Behavior:**
* The game starts with a POST request to the API with region and locale, and optionally round count.
* The game consists of a series of questions, with the total number of questions implied to be 10.
* Each question shows a country name and asks for its capital city, with multiple-choice options.
* Only countries that have capital city data are included.
* Countries are filtered by region, and if the region is not specified or is "World", all countries are considered.
* Countries are never repeated within a single game session.
* The game supports region filtering, with regions including the empty string or "World".
* Country names and capital names are translated based on the selected locale.
* When the locale changes mid-game, the current question reloads with translated names.
* If not enough countries with capitals are available for the selected region, the game cannot start and returns an error.
* The game keeps track of the player's score and total questions answered.
* The player's answer is submitted to the API, which checks if the answer is correct and updates the score.
* The game uses a session ID to keep track of the player's progress.
* The API uses JSON to encode and decode data.
* The game handles errors, such as invalid requests, method not allowed, and session not found, by returning error messages with corresponding HTTP status codes.
* The game defaults to English locale if no locale is provided.
* The game requires a session ID to retrieve the next question or submit an answer.
* The game returns the current question, session ID, and other relevant data in the API response.
* The game checks if the game is already finished before processing the player's answer.
