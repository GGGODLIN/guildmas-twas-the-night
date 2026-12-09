# 'Twas the Night

A Factory Automation for Guildmas Stop D. It runs on a schedule while I'm away and leaves a festive "naughty or nice" report on a small repo.

- **Trigger:** schedule, every night at 23:00 Asia/Taipei.
- **Where it runs:** on my own machine through the Factory desktop app (a local scheduled automation), using a bring-your-own-key model.
- **What each run does:** reads [GGGODLIN/guildmas-gingerbread-village](https://github.com/GGGODLIN/guildmas-gingerbread-village) without changing it, writes `reports/naughty-or-nice-YYYY-MM-DD.md` here with up to five "nice" and five "naughty" findings (each with a file:line reference) plus one line on overall health, and commits only that report.

The first scheduled run produced [reports/naughty-or-nice-2026-12-10.md](/reports/naughty-or-nice-2026-12-10.md).
