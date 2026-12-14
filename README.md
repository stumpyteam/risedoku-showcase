<p align="center"><img src="docs/banner.png" alt="Risedoku: endless sudoku where the board rises" width="100%"></p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.2-ff8a3d">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android%208%2B-3ddc84">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.2-7f52ff">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4">
  <img alt="Tests" src="https://img.shields.io/badge/automated%20tests-84-2ea44f">
  <a href="https://play.google.com/store/apps/details?id=com.stumpyteam.risedoku"><img alt="Status: live on Google Play" src="https://img.shields.io/badge/status-live%20on%20Google%20Play-2ea44f"></a>
</p>

<p align="center"><b><a href="https://play.google.com/store/apps/details?id=com.stumpyteam.risedoku">▶ Get Risedoku on Google Play</a></b><br><sub>Free, no ads. In English and French.</sub></p>

**Risedoku** is an endless sudoku for Android. Solve a band of three rows by real logic, and it clears and slides away while a new band rises from below. The board keeps rising toward a danger line. Correct numbers and clears push it back down. Chain clears for combos, and don't let it touch the line.

Every screen can be solved **by logic alone**, with no guessing, and the bands never run out.

> This is the **public showcase** for Risedoku: screenshots, features and changelog. The game's source code is private. **[Play it on Google Play](https://play.google.com/store/apps/details?id=com.stumpyteam.risedoku).**

---

## Contents
- [Screenshots](#screenshots)
- [Game modes](#game-modes)
- [Rules and effects](#journey-rules-and-their-effects)
- [Progression, shop and Pro](#progression-shop-and-pro)
- [Under the hood](#under-the-hood)
- [Design rules](#design-rules)
- [Roadmap](#roadmap)

---

## Screenshots

All images are rendered by the app itself (screenshot tests), not mock-ups.

<table>
<tr>
<td align="center"><img src="docs/screenshots/01-menu.png" width="200"><br><sub><b>Home</b>: Play, Journey, Daily Challenge, today's goal, Pro modes</sub></td>
<td align="center"><img src="docs/screenshots/02-endless-blueberry.png" width="200"><br><sub><b>Endless</b> in Blueberry with charms playing</sub></td>
<td align="center"><img src="docs/screenshots/05-journey-map.png" width="200"><br><sub><b>Journey</b>: the Sky climb map</sub></td>
<td align="center"><img src="docs/screenshots/15-daily-challenge.png" width="200"><br><sub><b>Daily Challenge</b> with the monthly stamp card</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/06-journey-ice.png" width="200"><br><sub>Chapter 3 · Thin Ice · Frozen Peaks</sub></td>
<td align="center"><img src="docs/screenshots/07-journey-volcano.png" width="200"><br><sub>Chapter 4 · Combo Heat · Volcano</sub></td>
<td align="center"><img src="docs/screenshots/08-journey-space.png" width="200"><br><sub>Chapter 5 · Gravity · Deep Space</sub></td>
<td align="center"><img src="docs/screenshots/09-level-card.png" width="200"><br><sub>Level card: rule + 3 star goals</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/10-golden-cells.png" width="200"><br><sub>⭐ Golden Cells effect</sub></td>
<td align="center"><img src="docs/screenshots/11-thin-ice.png" width="200"><br><sub>🧊 Thin Ice cracks</sub></td>
<td align="center"><img src="docs/screenshots/12-combo-heat.png" width="200"><br><sub>🌋 Combo Heat steam</sub></td>
<td align="center"><img src="docs/screenshots/13-gravity.png" width="200"><br><sub>🌌 Gravity pull</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/14-level-result.png" width="200"><br><sub>Level result with goal notifications</sub></td>
<td align="center"><img src="docs/screenshots/16-event.png" width="200"><br><sub>🎉 Harvest Festival event</sub></td>
<td align="center"><img src="docs/screenshots/17-shop-themes.png" width="200"><br><sub>Shop · live theme preview</sub></td>
<td align="center"><img src="docs/screenshots/18-shop-charms.png" width="200"><br><sub>Fireworks charm in the Galaxy theme</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/19-matcha.png" width="200"><br><sub>Matcha theme on the home screen</sub></td>
<td align="center"><img src="docs/screenshots/20-pro.png" width="200"><br><sub>Galaxy, one of the 7 animated Pro themes</sub></td>
<td align="center"><img src="docs/screenshots/21-achievements.png" width="200"><br><sub>🏆 Achievements</sub></td>
<td align="center"><img src="docs/screenshots/22-remix.png" width="200"><br><sub>🔀 Endless Remix</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/03-tutorial.png" width="200"><br><sub>Tutorial: guided sudoku lesson</sub></td>
<td align="center"><img src="docs/screenshots/04-tour.png" width="200"><br><sub>App tour with spotlight</sub></td>
<td align="center"><img src="docs/screenshots/23-leaderboard.png" width="200"><br><sub>Leaderboard sheet</sub></td>
<td align="center"><img src="docs/screenshots/24-not-enough-sparks.png" width="200"><br><sub>"Not enough sparks" tip</sub></td>
</tr>
</table>

**Concept art (planned):** the effects with full lighting. [Rule effects](docs/concepts/rule-effects-lighting.png) · [Charms](docs/concepts/charms-lighting.png)

---

## Game modes

| Mode | What it is | Access |
|---|---|---|
| ♾️ **Endless** | The core game: an infinite stream of fair bands. The line speeds up as you clear. The starting speed adapts to your last 3 runs. | Free |
| 🗺️ **Journey** | A climbing campaign: **5 chapters × 12 hand-tuned levels** (fixed seeds), each chapter with its own map and rule. **3 stars per level**: pass, beat the time, no mistakes. | Chapter 1 free · first level of every chapter free · rest Pro |
| 🏅 **Daily Challenge** | **One level a day, the same board for everyone.** A rule mix (0–2 rules), a twist (No Notes, Double Gold, Fast Start, Few Clues, Long Climb) and **weekday difficulty** (easy Monday → hard Sunday). | Free |
| 🎉 **Seasonal Events** | A limited-time 6-level climb with a special rule mix and an **event-only charm**. Harvest Festival (Nov 10–30), Winter Festival (Dec 18 – Jan 4). | Free |
| 🔀 **Endless Remix** | Endless with one Journey rule; each rule has its own best and its own leaderboard. | Pro |
| 🎓 **Tutorial** | "New to Sudoku" (guided lesson, then hints after 10 s / answer after 20 s) or "I know Sudoku" (app tour only). | Free |

## Journey rules and their effects

| | Rule | Map | What it does | On-board effect |
|---|---|---|---|---|
| 1 | — | 🌱 Sky climb | Learn the basics | — |
| 2 | ⭐ **Golden Cells** | ☀️ Sunrise Mesa | Each band has a golden cell. Solve it and the line drops; miss it and the line jumps | Gold shimmer, sparkle burst toward the line, red flash on a miss |
| 3 | 🧊 **Thin Ice** | 🏔️ Frozen Peaks | Only 3 mistakes; the third ends the level | Frost corners, cracks that stay |
| 4 | 🌋 **Combo Heat** | 🌋 Volcano | Single clears barely help; combos push the line way back | Glowing board edge, embers, cooling steam on combos |
| 5 | 🌌 **Gravity** | 🌌 Deep Space | The pull grows while a band stays unsolved; clears reset it | Star streaks pulled to the line, shockwave on clears |

Rule effects use each rule's signature colour so the rule is recognisable in any theme.

## Progression, shop and Pro

- **Sparks ✨** are the soft currency:
  - **Earned:** daily goals (≈ ✨53/day, ✨100 bonus every 7th streak day), Journey stars (✨10 per new star, paid once), achievements, and a ✨100 welcome bonus.
- **Shop: themes.** Classic Light/Dark are free.
  - **6 spark themes:** Matcha, Blueberry, Coral Reef, Arctic Frost, Maple, Dracula. First one ✨500, then ✨1,000 each.
  - **7 animated Pro themes:** Midnight Neon, Sakura, Cyberpunk, Aurora, Galaxy, Moonlit Pines, Christmas.
  - **Live preview:** tap a theme to see the whole game screen in it before you buy.
- **Shop: charms.** 19 effects in 8 slots (clear burst, combo flair, line style, number pop, selection, number style, tile shape, game-over badge), ✨300–800 each, plus Lightning with Pro. One per slot, and they stack. Plus **earned-only charms** from the Daily Challenge (monthly) and events.
- **Risedoku Pro: US$4.99, one-time, no ads, never pay-to-win.**
  - Includes: Pro themes, the Lightning charm, 2× daily-goal sparks, Journey chapters 2–5, Endless Remix, Achievements and a supporter badge.
  - The endless game and its leaderboard stay **free and equal**.
- **Google Play Games:**
  - **6 leaderboards:** High score, Daily Challenge, and 4 Remix boards.
  - **15 achievements**, 410 points.
  - Private profiles get a one-card "go public" guide.

## Under the hood

- **Your run is saved:** leave any time, even if Android closes the app, and Continue picks it up.
- **Your progress has a backup:** save it to a file and restore it from Settings, with no account needed.
- **Never stuck, never guessing:** a custom logic solver checks every screen before you see it. Bands are generated endlessly, and each one can be solved by logic alone with no guessing.
- **Built natively for Android** with Kotlin and Jetpack Compose; a soft "clay" look drawn entirely in code.
- **No account, no ads, no tracking.** Your progress stays on your phone, with a copy in your own Google account if your phone's backup is on. Leaderboards and achievements use Google Play Games only if you sign in.
- **Tested:** 84 automated tests, including screenshot tests that render the real screens shown above.

## Design rules

- **Charms never have their own colours.** They use the active theme's 4 charm colours (accent, your-number colour, secondary, highlight), and so does their lighting. Every new theme must define these 4 colours; every new charm may only use them. The Shop shows them as dots on each theme.
- **Rule effects** use the rule's signature colour so the rule reads the same in any theme.
- **Never pay-to-win:** the endless mode and its leaderboard are free and equal. Shop items are cosmetic.
- **Original only:** mechanics, art, names and sounds are our own.

## Roadmap

**Done**
- [x] Launched on Google Play (December 2026)
- [x] Animations for all 7 Pro themes
- [x] Google Play purchase for Pro (US$4.99, one-time)
- [x] Leaderboards and achievements published, with their icons
- [x] French

**Next**
- [ ] Lit rule effects and lit charms (one shared lighting system), plus a "Fancy effects" switch if needed
- [ ] Spring and summer events
- [ ] Monthly charms for January–October

---

<sub>© 2026 Stumpy Team. All rights reserved. Version history: [CHANGELOG](CHANGELOG.md). The Dracula theme uses the Dracula colour palette (draculatheme.com), used under the MIT licence and credited in the app. Google Play is a trademark of Google LLC.</sub>
