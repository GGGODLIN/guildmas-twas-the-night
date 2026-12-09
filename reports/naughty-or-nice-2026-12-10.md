# Twas the Night — Naughty or Nice

10 December 2026 · Asia/Taipei · Gingerbread Village at `14bde1f429e005ff5dddde3c08ef76bfec02b82e`

## Nice

- **A warm welcome for keyboard visitors.** Native, named cottage buttons respond to Enter and have a visible focus ring. `index.html:196`, `style.css:312`
- **Every lit cottage counts once.** The live status announces progress, and pressing a lit cottage again leaves the tally unchanged. `index.html:192`, `main.js:7`
- **A quieter snowfall on request.** Reduced-motion settings stop the snowfall and skip the candy-cane drop animation. `style.css:421`, `style.css:324`
- **Room for the whole village.** The cottage grid wraps into two rows on narrow screens and fit without horizontal scrolling at 320 px. `style.css:253`

## Naughty

- **Give the snowfall a pause.** Snow runs indefinitely by default. Visitors who want to stop it must change their system motion preference because the village offers no pause control. `style.css:359`, `index.html:373`
- **Make the one-way lighting clear.** `aria-pressed` exposes each cottage as a toggle, but activating a lit cottage again cannot turn it off. Use one-shot action semantics and announce the lit state separately. `index.html:196`, `main.js:7`

**Overall health.** The village lights up from the keyboard and counts each cottage correctly. An in-page snow pause and clearer one-shot controls are the two accessibility priorities.
