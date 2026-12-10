# Twas the Night — Naughty or Nice

10 December 2026 · Asia/Taipei · Gingerbread Village at `14bde1f429e005ff5dddde3c08ef76bfec02b82e`

## Nice

- **A warm welcome at every door.** Each cottage uses a named native button, and keyboard focus gets a visible outline. `index.html:196`, `style.css:312`
- **One light per cottage.** The live status reports progress, and repeat presses leave the count unchanged. `index.html:192`, `main.js:7`, `main.js:13`
- **A still winter night on request.** Reduced-motion settings stop the snow and skip the candy-cane drop. `style.css:324`, `style.css:421`
- **Room for the whole village.** The narrow layout arranges the five cottages in rows of two and three. `style.css:253`, `style.css:260`, `style.css:267`
- **Candy canes from one recipe.** The SVG defines the candy cane once and reuses it across cottage illustrations. `index.html:63`, `index.html:225`, `index.html:260`

## Naughty

- **Give the snowfall a pause.** Snow loops indefinitely by default. Visitors who want to stop it have to use the system’s reduced-motion setting. `index.html:373`, `style.css:359`, `style.css:421`
- **Make the one-way lighting clear.** `aria-pressed` presents each cottage as a toggle, but a second press leaves it lit. Make the action reversible or expose it as a one-time action. `index.html:196`, `main.js:7`
- **Count the cottages before the first light.** The initial tally hard-codes five. If a cottage is removed, the page starts at “0 of 5” and corrects itself to “1 of 4” only after the first press. `index.html:192`, `main.js:13`

**Overall health.** The lighting and tally work for all five cottages. An in-page snow pause and clearer control semantics are the main accessibility priorities.
