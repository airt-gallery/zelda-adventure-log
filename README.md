# Zelda adventure log

A simple on-device adventure log for playing the Zelda games. Tick off main quest steps, gear and side quests as you play, add your own quests with a short note, keep adventure notes, see your progress and what's up next, and start a new adventure with a simple reset.

Built by MSTR BLDR on **AiRT Official**. An unofficial fan reference, made for fun and written in our own words. Quest and item names are general descriptions, not official names. Not affiliated with or endorsed by Nintendo.

## What it does

- **Three ready-made lists:** Main quest (9 steps), Gear and items (8) and Side quests and extras (6), each with a one-line note in our own words. No official names, maps, item art, logos, symbols, stills or trademarked fonts.
- **Tick off a quest:** tap a quest (or its tick box) to mark it done; tap again to untick.
- **My quests:** add your own quest with an optional short note. Your quests count in your progress. Removing one takes two taps.
- **Adventure notes:** a notes box for hints and where you got stuck, saved as you type.
- **Progress:** done out of total, a percentage, a progress bar, a count for each section, and the next main quest step.
- **Still to do:** one tap hides what you've finished.
- **Start a new adventure:** tap once, then tap again to clear every tick, your own quests and your notes.
- Saved in this browser only (key `zelda-adventure-log-data`). Works offline. One file, plain HTML, CSS and JavaScript. No libraries, web fonts, images, trackers or Ai features.

## How it was tested

Checked in headless Chrome with the internet switched off (39 automated checks, all pass). Progress worked out by hand: 3 of 23 = 13%, 2 of 24 = 8%, 7 of 24 = 29%, 8 of 24 = 33%, 24 of 24 = 100%. Also checked: section counts, up next moves on, own quests and notes are added, ticked, removed (two taps) and kept after a reload, Still to do hides finished quests, reset needs two taps and clears everything, keyboard ticking, typed text is shown as plain text (no HTML injected), bad saved data falls back safely, no sideways scroll on a phone, works at desktop width, no network requests and no console errors.

## How to run

**Use it free:** https://airt-gallery.github.io/zelda-adventure-log/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

## The ASTARR prompt used

PROBLEM: When we play a Zelda game, we lose track of which quests we've finished and which items we still need, and our notes end up on scraps of paper.

ASTARR PROMPT

ACT AS: A long-time adventure-game fan who builds simple phone apps.

SPECIFIC TOPIC: An adventure log for playing The Legend of Zelda games, for a family playing together. Write every quest and item in your own words, as plain general descriptions, not official names. No text from the games or guides, and no official maps, item art, logos, symbols or fonts.

ACTIONS: Give me a checklist of main quest steps, gear and items, and side quests I can tick off as I play. Let me add my own quests with a short note, and keep a notes box. Show how far through I am overall and for each section, and what's up next. Add a reset that asks before it clears. Test the ticking, the progress sums and the saving by hand.

RESULT&RULES: I want a mobile app with big buttons and a calm, clean look, saved on this phone only. No connections to the internet or Ai tools. Family-friendly, and marked as an unofficial fan reference.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code: MIT. See [LICENSE](LICENSE). The Legend of Zelda and the world it comes from belong to Nintendo; the licence covers only our code and wording.

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
