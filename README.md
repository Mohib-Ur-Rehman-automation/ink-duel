
<img src="banner.png" alt="Ink Duel: nine opponents in three acts, drawn in ink" width="100%">

# Ink Duel

A one-screen browser game where the stroke you draw is the attack. Nine opponents in three acts, one brush, no install.

**Play it:** https://mohiburrehman.itch.io/ink-duel or https://mohib-ur-rehman-automation.github.io/ink-duel/

**Watch the trailer:** https://youtu.be/eA9YHhybKLE

**Follow along:** [YouTube](https://www.youtube.com/@MohibUrRehmanGames) · [Instagram](https://www.instagram.com/mohiburrehmangames/) · [TikTok](https://www.tiktok.com/@mohiburrehmangames)

> They took your name, stroke by stroke. Cut it back.

## How to play

Draw on the page with a mouse, a trackpad or a finger. The first fight teaches you as you go.

|Move|How|What it does|
|-|-|-|
|**Cut**|One fast line through the opponent|Damage. Slow lines do nothing.|
|**Parry**|Cut across a red line before it lands|Cancels the attack, gives back the ink the stroke cost and makes the opponent reel. Cut it late, in the last stretch before it lands, for a PERFECT and extra ink.|
|**Guard**|Tap or click anywhere, press Space, or put down a second finger|Blocks for about a second. Raised right before the hit, it's a perfect guard: your ink comes back and the opponent reels. Guarding again straight away costs more each time.|
|**Break**|Hold still until the ink pools, then cut|Full damage into an opening. Costs a lot of ink.|

From the second opponent on, a plain cut only chips an opponent that isn't reeling. Make it reel first (parry, perfect guard or Break), then cut.

Every stroke and guard spends ink. Run dry and your strokes do nothing until it refills.

### Reading the attacks

|You see|Answer|
|-|-|
|Thin red line|Cut it, or guard|
|Red line from the edge of the page|Cut it, or guard. The edge flashes first.|
|Broken (dashed) red line|Guard. It's too fast to cut.|
|Thick red line|Cut it. A guard shatters.|
|Red ring growing outward|Guard. It cannot be cut.|
|Red line that fades|A feint. Let it fade: cut it early and the real one comes at once.|
|Pale line|Wait. It can't be cut until it sets solid red, then cut.|
|A letter, written stroke by stroke|Cut its strokes in the order it wrote them.|
|Two lines, one true|Cut only the one from its blade. The lie frosts over.|
|A line rising from the sea|Cut it on dry page. A cut through a pool costs extra ink.|

Keys: `P` pause, `Space` guard, `T` light/dark, `M` mute. `Esc` is left alone so it can always leave fullscreen. **Settings** (top right) holds the theme, separate music and sound volumes, **Slow ink** (the whole fight at 85% speed) and the tutorial replay.

## The nine

**Act I**

1. **Hollow Reed.** It bends. It does not hurry. The tutorial.
2. **The Bellwether.** Where its bell goes, the rest follow.
3. **Nine Crows.** Nine of them. Each cut leaves fewer.

**Act II**

4. **Oak Gall.** It writes pale. Nothing it writes can be cut until it sets.
5. **The Rubricator.** It writes in red, and in order.
6. **Winter Magistrate.** It shows one line and means another.

**Act III**

7. **The Inkstone.** Its sea drinks the ink of every cut.
8. **Pine Soot.** It burns for its soot. Read the smoke.
9. **The Unsigned.** The ink was always its own.

Every opponent fights in three phases. Its body changes as it gets hurt, and so does the way it fights. Each act gets a little harder than the last.

## Progress

* **The name seal:** each opponent you cut down returns one stroke of your name, 信, written in brush order. Nine strokes and it's whole.
* **27 marks:** three per opponent. Beat it, beat it without being hit, and its own challenge. The card before each fight shows them.
* **Act III checkpoints:** lose a long fight in Act III and you can retry from the phase you reached.
* **Help when you're stuck:** every first showing of a new attack is safe and explained. Lose, and the result screen says what hit you most and how to answer it. Lose three times to the same opponent and a short **Drill** on that attack opens.

Progress and settings are saved in your own browser and sent nowhere. Marks from v2.1 carry over.

The official versions send anonymous play counts to [GoatCounter](https://www.goatcounter.com/) (fight started, won or lost and what hit you most, tutorial finished, input type, script errors) so I can see where players get stuck. No cookies, no personal data, nothing sent from unofficial copies.

## What is in the folder

* `index.html`: the whole game, about 2,750 lines of plain HTML and JavaScript on a 2D canvas. No libraries, no build step.
* `audio/`: the music and hit sounds, made from public-domain (CC0) instrument recordings and retuned for the game. Each act has its own theme, and each opponent its own tune.
* `fonts/`: IM Fell English SC, Shippori Mincho B1, Zhi Mang Xing, Newsreader and Anton, all under the SIL Open Font License 1.1.
* `CREDITS.txt`: where the recordings and fonts come from.

To play without internet, download `Ink-Duel-v3.1-offline.html` and open it. The normal `index.html` needs a local server (for example `python -m http.server`), because the browser may block the music when it is opened straight from disk. Opened straight from disk, the browser may block it, so serve the folder (for example `python -m http.server`) to play it locally.

## What's new in v3

Current version: **v3.1** (December 2026).  

**New in v3.1:** the layout is reworked for phones, tablets and computers, the opponent shows on the win, loss and ending screens, and the "Its life" label no longer covers the phase pips.

* **Three acts, nine opponents.** Four are new: Oak Gall, The Rubricator, The Inkstone and Pine Soot. The Winter Magistrate is now VI and The Unsigned is IX.
* **New moves in every phase.** The Winter Magistrate shows two lines and only one is true. The Unsigned borrows moves from the others.
* **Opponents don't guard anymore.**
* **A new look.** Dark mode has a night version of each act.
* **Recorded music.** Real instrument recordings in place of the synthesised score, with new sounds for guard, parry and PERFECT.
* **Act III checkpoints,** and a tutorial that waits for you, with a Next button between steps.
* The Daily Duel is out for now.

## Earlier versions

* **v2.1** (December 2026): strokes read the same on every device, parries give their ink back, more time to draw, a loss coach, the Drill and Slow ink.
* **v2.0** (1 December 2026): a real tutorial, three phases per opponent, perfect guards and the openings rule, the name seal, marks, Daily Duel and full support for phones and big screens.

## How it was made

Designed and directed by Mohib Ur Rehman. The code was written by Claude (Anthropic). Version 1 took one evening in November 2026; version 2 took several weekend sessions at the end of that month; v2.1 came in December from player feedback; v3 followed in mid-December. I played each build, said what was wrong, and chose what stayed.

## Known limits
 
* Firefox is not fully tested yet.

## Official versions

Ink Duel is only published by me, at:

* https://mohiburrehman.itch.io/ink-duel
* https://mohib-ur-rehman-automation.github.io/ink-duel/
* this repository

If you find it anywhere else, it is an unofficial copy.

## Licence

© 2026 Mohib Ur Rehman. All rights reserved. You can play it and read the code, but you may not copy, re-upload, modify or sell it without my permission. See `LICENSE`.

Versions published before 23 November 2026 were MIT-licensed.

The music recordings are public domain (CC0) and the fonts are under the SIL Open Font License 1.1. See `CREDITS.txt`.
