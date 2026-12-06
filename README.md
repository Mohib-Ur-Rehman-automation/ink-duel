<img src="banner.png" alt="Ink Duel: five opponents drawn in ink" width="100%">

# Ink Duel

A one-screen browser game where the stroke you draw is the attack. Five opponents, one brush, no install.

**Play it:** https://mohiburrehman.itch.io/ink-duel or https://mohib-ur-rehman-automation.github.io/ink-duel/

**Trailer:** [https://youtu.be/po0fJlDG0Bw](https://www.youtube.com/watch?v=-vbhNy9mV_w)

> They took your name, stroke by stroke. Cut it back.

## How to play

Draw on the page with a mouse, a trackpad or a finger. The first fight teaches you as you go.

|Move|How|What it does|
|-|-|-|
|**Cut**|One fast line through the opponent|Damage. Slow lines do nothing.|
|**Parry**|Cut across a red line before it lands|Cancels the attack, gives back the ink the stroke cost and makes the opponent reel. Cut it late, in the last stretch before it lands, for a PERFECT and extra ink.|
|**Guard**|Tap or click anywhere, press Space, or put down a second finger|Blocks for about a second. Raised right before the hit, it's a perfect guard: your ink comes back and the opponent reels. Guarding again straight away costs more each time.|
|**Break**|Hold still until the ink pools, then cut|Goes through an opponent's guard ring. Costs a lot of ink.|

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

Keys: `P` pause, `Space` guard, `T` light/dark, `M` mute. `Esc` is left alone so it can always leave fullscreen. **Settings** (top right) holds the theme, separate music and sound volumes, **Slow ink** (the whole fight at 85% speed) and the tutorial replay.

## The five

1. **Hollow Reed** bends and does not hurry. The tutorial.
2. **The Bellwether** tolls rings you cannot cut, and hides behind a guard ring you have to Break.
3. **Nine Crows** attacks from the edges. Count its health in birds.
4. **Winter Magistrate** shows one line and means another.
5. **The Unsigned** wants the whole page.

Every opponent fights in three phases. Its body changes as it gets hurt, and so does the way it fights.

## Progress

* **The name seal:** each opponent you cut down returns one stroke of your name, written in brush order. Five strokes and it's whole.
* **15 marks:** three per opponent. Beat it, beat it without being hit, and its own challenge. The card before each fight shows them.
* **Daily Duel:** one fight a day, the same for everyone, built from the date with a twist. Keep a streak going.
* **Help when you're stuck:** every first showing of a new attack is safe and explained. Lose, and the result screen says what hit you most and how to answer it. Lose three times to the same opponent and a short **Drill** on that attack opens.

Progress and settings are saved in your own browser and sent nowhere.

The official versions send anonymous play counts to [GoatCounter](https://www.goatcounter.com/) (fight started, won or lost and what hit you most, tutorial finished, input type, script errors) so I can see where players get stuck. No cookies, no personal data, nothing sent from unofficial copies.

## What is in the file

Everything is in `index.html`: about 1,750 lines of plain HTML and JavaScript on a 2D canvas, no libraries, no build step, no server.

* **Ink:** brush strokes with speed-based width, flying droplets that dry into the page, a paper texture generated at load.
* **Opponents:** five procedurally drawn bodies, each with three phases of attack patterns.
* **Music:** a written theme and three original opponent themes on one five-note scale, synthesised in the browser. The music builds with each phase of a fight. No audio files.
* **Fonts:** Anton and Newsreader, bundled inside the file under the SIL Open Font License, so it works offline.
* **Screens:** laid out for phones held either way, tablets, laptops, 4K and ultrawide.

## What's new in v2.1

Current version: **v2.1** (December 2026). Three players said the same thing about v2: the later fights left no time to draw. v2.1 fixes the reasons, without adding content.

* **Strokes read properly on every device.** A cut counts the moment it touches, and stroke speed is measured the same way on a mouse, a trackpad and a phone.
* **Fair ink.** Parries give their ink back and perfect parries add more, so defending well never runs you dry.
* **Time to draw.** Red lines last longer, and rings land exactly where they show.
* **Teaching.** Every opponent opens with the attack it introduces, shown safely the first time. A loss coach, a Drill after three losses, and Slow ink in Settings.
* **Smoother page turn** on The Unsigned, and the opponent stops attacking once you're Erased.

## What was new in v2

v2.0 (1 December 2026): a real tutorial, three phases per opponent, perfect guards and the openings rule, a new guard (tap instead of drawing a circle), the name seal, marks, Daily Duel, a written score, separate music and sound volumes, a redesigned title and result screens, a new opponent order, and full support for phones and big screens.

## How it was made

Designed and directed by Mohib Ur Rehman. The code was written by Claude (Anthropic). Version 1 took one evening in November 2026; version 2 took several weekend sessions at the end of that month; v2.1 came in December from player feedback. I played each build, said what was wrong, and chose what stayed.

## Known limits

* Tested in Chrome on a laptop and on a phone, and on an iPhone 13 Pro with sound. Firefox is not fully tested yet.
* v2.1 was tuned with bot players on mouse, trackpad and touch, and with my own play. Feedback on the later fights is welcome.

## Official versions

Ink Duel is only published by me, at:

* https://mohiburrehman.itch.io/ink-duel
* https://mohib-ur-rehman-automation.github.io/ink-duel/
* this repository

If you find it anywhere else, it is an unofficial copy.

## Licence

© 2026 Mohib Ur Rehman. All rights reserved. You can play it and read the code, but you may not copy, re-upload, modify or sell it without my permission. See `LICENSE`.

Versions published before 23 November 2026 were MIT-licensed.

The bundled fonts are © Vernon Adams (Anton) and Production Type (Newsreader), under the SIL Open Font License 1.1.
