**Purpose:** Practice exact flag colors: one annotated region shows a **live preview** of your current slider color; you match the real flag with hue / saturation / brightness sliders.

**Rules & behavior**

- Only flags that have been **curated with `data-fi-guess` annotations** in the Twemoji SVGs appear in this mode (see allowlist in `internal/games/flagcolor/allowlist.json` and `CONVENTION.md` in the same package).
- **Easy** uses regions tagged `easy` or `both`; **hard** uses `hard` or `both`. Hard rounds apply a slight score multiplier on the server (90% of the computed points).
- The server stores the target color from the SVG fill and scores your guess using **ΔE (CIE76)** in Lab space; points scale from a perfect match down to zero past a distance threshold.
- Each round picks a random eligible country and annotated region (no repeats until the pool is exhausted, then the used set resets).
- While guessing, that region tracks your slider color. The picker uses **vertical hue / saturation / brightness tracks** plus a large live preview swatch.
- After submit, a **split comparison card** shows your color vs the original with **HSB labels**, a **0.00–10.00** round score (derived from server points), **ΔE**, and a short tier phrase — no binary correct/incorrect overlay. The flag is shown with **true colors**; tap **→** or wait to continue.
- Region filter and locale apply like other games (country name label uses translations).
- Round outcomes can be appended to `localStorage` under `flag_color_rounds` for future reporting / adaptive practice.

**API** (JSON, session id per game)

- `POST /api/game/flag-color/start` — body: `region`, `locale`, `roundCount`, `difficulty` (`easy` | `hard`).
- `GET /api/game/flag-color/question?sessionId=&locale=` — next or current question payload.
- `POST /api/game/flag-color/answer` — body: `sessionId`, `questionId`, `r`, `g`, `b` (0–255).
- `GET /api/game/flag-color/score?sessionId=`

**Frontend route:** `/flag-color-game`
