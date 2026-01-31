# Worldle

**Purpose:** Guess the mystery country using unlimited guesses with feedback hints about continent, population, and area.

**Rules & Behavior:**

- Single round game - guess until you find the correct country
- A random country is selected as the target
- Player makes guesses by typing country names
- Each guess provides feedback:
  - Continent/Region: Shows if your guessed country is in the same region as the target
  - Population: Shows if target has higher/lower population, with proximity indicators (very_close, close, somewhat_close, far)
  - Area: Shows if target has higher/lower area, with proximity indicators
- Proximity is calculated as percentage difference: ≤10% = very_close, ≤25% = close, ≤50% = somewhat_close, >50% = far
- Country matching supports locale-aware name matching (common name, official name, translated names, CCA2, CCA3)
- If a guess doesn't match any country, an error is returned
- Correct answer is only revealed when you guess correctly
- Game ends immediately upon correct guess
- No score or round limit - pure puzzle solving
