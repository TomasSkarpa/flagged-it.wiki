# Shape Game

**Purpose:** Identify countries by their geographic shape/borders displayed on a map.

**Rules & Behavior:**

- Game consists of 10 rounds
- Each round displays a country's shape (GeoJSON) without labels
- Player guesses the country name via text input
- Server validates guesses by matching against country names (supports multiple name formats)
- Countries are randomly selected from available pool
- Score increases by 1 for each correct answer
- Game ends after 10 rounds
- Supports region filtering (World, Africa, Americas, Asia, Europe, Oceania)
- Only countries with available GeoJSON data are included
- If a guess doesn't match any country, an error is returned but the round continues
- Correct answer is revealed after each guess
- Country names are translated based on your selected locale
