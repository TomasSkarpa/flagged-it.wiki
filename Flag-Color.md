**Purpose:** The flagcolor game package implements a color-guessing game where players are presented with a flag and must guess the color of a specific region.

**Rules & Behavior:**
* The game consists of multiple rounds, with a configurable round limit (default 10).
* Each round presents a flag with an annotated region (guessable part).
* The player is asked to guess the color of the region by providing RGB values.
* The game supports difficulty modes: easy and hard.
* The game supports region filtering, with a default region of "World".
* The game supports locale-based country name translation.
* The game ensures that each country is only used once per session, with the option to reset the country pool.
* The game keeps track of the player's score and total rounds played.
* The game uses a pool of countries, with each country having a unique CCA2 code.
* The game skips countries that have already been used in the current session or have invalid SVG regions.
* The game regenerates a new question if the current session's country pool is exhausted or if no eligible challenge is found.
* The game validates player input, including checking for valid session IDs, country codes, and RGB values.
* The game handles errors and edge cases, such as invalid requests, session not found, and game already finished.
* In hard mode, imperfect matches are scaled down by 10%.
* The game uses CIE76 ΔE* in Lab space to calculate color differences.
* The game awards points based on the color difference, with a maximum of 100 points per round.
* The game returns a JSON response with the question details, including the flag URL, country options, and question ID.
