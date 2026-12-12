# Twas the Night - naughty or nice

2026-12-12 · Asia/Taipei · Gingerbread Village at `14bde1f429e005ff5dddde3c08ef76bfec02b82e`

## Nice

- **A welcome at every door.** All five cottages use named native buttons, with a visible keyboard focus outline. `index.html:196`, `style.css:312`
- **Every lit window counts.** The live tally announces progress, and each cottage adds to the count only once. `index.html:192`, `main.js:7`, `main.js:13`
- **A still winter scene when requested.** Reduced motion stops the snowfall and skips the candy cane drop. `style.css:324`, `style.css:421`
- **A village that fits the postcard.** Narrow screens get their own landscape and a two-row cottage layout. `style.css:217`, `style.css:225`, `style.css:253`

## Naughty

- **Give the snow a rest.** Snowfall runs continuously by default. Visitors who leave their system motion preference unchanged have no on-page way to pause it. `index.html:373`, `style.css:359`, `style.css:421`
- **Clarify how the house lights work.** `aria-pressed` announces a toggle, but a second activation cannot switch the lights off. `index.html:196`, `main.js:7`
- **Count the cottages before opening.** The starting tally hardcodes five houses. If a cottage is removed, the total stays at five until the first activation. `index.html:192`, `main.js:13`

**Overall health.** All five cottages light and count correctly. The snow pause and one-way light controls are the main accessibility gaps.
