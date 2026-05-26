**Purpose:** The flagcolor game package implements a color-guessing game where players are presented with a flag and must guess the color of a specific region.

**Rules & Behavior:**
* The game consists of multiple rounds, with a configurable round limit (default 10).
* Each round presents a flag with a hidden color target.
* The player is asked to guess the color by providing RGB values.
* The game supports two difficulty modes: easy and hard.
* In hard mode, imperfect matches are scaled down by 10%.
* The game uses the CIE76 ΔE* color distance metric to calculate the difference between the player's guess and the correct color.
* The scoring curve uses a concave decay between deltaPerfect (5.0) and deltaZero (72.0).
* The game rewards players generously for near-misses, with a scoring curve that trends toward zero as the color drifts far from the target.
* The game supports region filtering, with a default region of "World".
* The game supports locale-based country name translation.
* The game uses a pool of countries, with each country having a set of annotated regions (guessable parts) in its flag SVG.
* The game skips flags with invalid or empty SVG regions.
* The game ensures that each country is only used once per session, with the option to reset the country pool.
* The game returns a JSON response with the question details, including the flag URL, country name, and maximum points per round.
* The game handles errors and edge cases, such as invalid requests, session not found, and game already finished.
