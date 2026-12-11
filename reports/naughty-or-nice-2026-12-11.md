# Twas the Night - naughty or nice

11 December 2026 · Asia/Taipei · Gingerbread Village at `14bde1f429e005ff5dddde3c08ef76bfec02b82e`

## Nice

- **A warm welcome at every door.** Each cottage has a named native button, with a visible outline for keyboard focus. `index.html:196`, `style.css:312`
- **Every lit window counts.** The live tally announces progress, and repeated presses leave the count steady. `index.html:192`, `main.js:7`, `main.js:13`
- **A quiet winter night.** Reduced-motion settings stop the snowfall and skip the candy-cane drop. `style.css:324`, `style.css:421`
- **One recipe for candy canes.** The cottage illustrations reuse a shared SVG shape. `index.html:63`, `index.html:225`, `index.html:368`

## Naughty

- **Give the snow a rest.** The snowfall loops by default, and the page offers no control to pause it. `index.html:373`, `style.css:359`, `style.css:421`
- **Clear up the cottage controls.** `aria-pressed` presents the cottage as a toggle, but activating it again cannot turn the light off. `index.html:196`, `main.js:7`
- **Check the list before the first light.** If a cottage is removed, the tally still opens at “0 of 5” and switches to “1 of 4” only after the first light. `index.html:192`, `main.js:13`

**Overall health.** All five cottages light and count correctly. An on-page snow pause and clearer one-way controls are the main accessibility priorities.
