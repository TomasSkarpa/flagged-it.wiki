# Higher Lower

**Purpose:** Guess whether the next country has a higher or lower value (population or area) than the current country.

**Rules & Behavior:**

- Game consists of 10 rounds
- Each round shows two countries and asks if the next country has higher or lower population/area
- Comparison type can be set to "population" or "area" (defaults to population)
- First round randomly selects a starting country
- Subsequent rounds use the previous round's "next country" as the new "current country"
- The next country is always different from the current country
- Score increases by 1 for each correct guess
- Game ends after 10 rounds
- If guess is invalid (not "higher" or "lower"), an error is returned but round continues
- Both countries are revealed after each guess showing their actual values
- Game requires at least 2 countries to be available
