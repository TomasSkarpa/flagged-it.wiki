# Capital City

**Purpose:** Identify capital cities when given a country name and flag.

**Rules & Behavior:**

- Game consists of 10 rounds
- Each round shows a country's flag and asks for its capital city
- Two difficulty modes: Regular (multiple choice with 4 capital options) and Intermediate (text input)
- Only countries that have capital city data are included
- Countries are never repeated within a single game session
- Capital options are shuffled randomly each round
- Score increases by 1 for each correct answer
- Game ends after 10 rounds
- Supports region filtering (World, Africa, Americas, Asia, Europe, Oceania)
- In Intermediate mode, capital matching is case-insensitive and matches against all capital names if a country has multiple capitals
- Country names and capital names are translated based on your selected locale
- When language changes mid-game, the current question reloads with translated names
- If not enough countries with capitals are available for the selected region, game cannot start
