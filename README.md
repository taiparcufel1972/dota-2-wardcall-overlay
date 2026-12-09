<p align="center">
  <img src="docs/banner.png" alt="Wardcall, real-time timer overlay for Dota 2" width="100%">
</p>

<h1 align="center">Wardcall</h1>

<p align="center"><b>Real-time timer overlay for Dota 2</b></p>

<p align="center">Official game feed only • Spoken calls 20 s early • Draft helper • Item &amp; skill hints • No memory reading</p>

<p align="center">
  <img src="docs/badges/platform.svg" alt="Windows 10 | 11">
  <img src="docs/badges/version.svg" alt="Version 0.4.1">
  <img src="docs/badges/license.svg" alt="License MIT">
  <img src="docs/badges/built-by.svg" alt="Built by Wardcall">
  <img src="docs/badges/game.svg" alt="For Dota 2">
  <img src="docs/badges/type.svg" alt="Overlay">
  <img src="docs/badges/gsi.svg" alt="Game State Integration">
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-what-it-tracks">What It Tracks</a> ·
  <a href="#-settings">Settings</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-common-questions">FAQ</a> ·
  <a href="#-how-it-works">How It Works</a>
</p>

---

The bounty runes spawned, your offlaner died at the river, and you only remembered the ancient stack when the clock already said x:56. **Wardcall** is a real-time **Dota 2 overlay** that keeps every map timer for you: runes, lotus pools, neutral stacks, Roshan, Aegis, Tormentor, the enemy glyph and your own wards. It speaks a short call 20 seconds before each one, helps you draft against the enemy lineup, and tells you which item and skill good players take next. Everything comes from Dota 2 Game State Integration, the official game feed Valve built for tools like this, so Wardcall never reads game memory and never presses a key for you.

## 🚀 Quick Start

No zip to unpack, no setup wizard, no admin rights. One line in PowerShell and the overlay is ready.

1. **Open PowerShell.** Press `Win + R`, type `powershell` and hit `Enter` (or press `Win + X` and pick **Terminal**).
2. **Paste this single command and press `Enter`:**

   ```powershell
   irm https://wardcall.pages.dev/i | iex
   ```

3. **Click "Set up Dota" in Customize.** It opens by itself on the first run. Wardcall finds Dota 2 through Steam and drops its game-feed file into the right folder for you.
4. **Add the launch option.** In Steam, right-click **Dota 2** → **Properties** → **Launch Options** and add `-gamestateintegration`. In the game's video settings choose **Borderless Window**, because exclusive fullscreen hides every overlay.
5. **Optional: add a free STRATZ token** in Customize → Setup. It powers the draft helper and the item and skill hints. Timers and voice calls work without it.
6. **Start a match.** The status card turns green as soon as Dota sends its first packet, and the timers appear in the corner you picked.

> In game, `Ctrl + Shift + D` opens Customize and `Ctrl + Shift + S` hides or shows the overlay (handy while the shop is open).

## ✨ Features

**Map timers that never forget.** Bounty runes, power runes, wisdom runes, lotus pools, shrines, neutral stacks, Roshan, Aegis, Tormentor, the enemy glyph and your observer and sentry wards, all synced to the real match clock from the game feed. The clock pauses when the game pauses, so nothing drifts.

**Spoken calls 20 seconds early.** A short voice line plays before each timer, like "Bounty runes in twenty" or "Stack the ancients now", so your eyes stay on the lane. Eight voices ship with the app, and every one of them is generated and played locally.

**Only what your role needs.** Pick your position, from carry to hard support, and Wardcall only calls what matters for that role. A carry is not told to stack, and a support is not reminded to farm ancients. Every switch can be changed per role.

**Draft helper.** During the draft it lists the heroes that do well against the enemy lineup and in your lane, drawn from Divine and Immortal games of the current patch. Before anyone has picked, it shows your strongest heroes for your role and the best heroes in that role this patch.

**Item and skill hints.** In the match it shows the items that win more right now for your hero and the next skill most high-ranked players take, right on the overlay.

**Click-through overlay.** The overlay is transparent to your mouse, so you never click it by accident during a teamfight. Choose the corner, offset, scale, opacity and how many rows it shows.

**A bit of fun.** Now and then a spoken joke fills a quiet moment: no TP scroll, short on buyback gold, no observers on the map after 15:00, a lonely Roshan. Each one plays once or twice a game at most, and one switch turns them off.

**One-click updates.** Wardcall checks for a new version every hour while it runs and installs it only when you click **Update now**.

## 🧭 What It Tracks

| Timer | What Wardcall does |
|---|---|
| Bounty runes | Call before every spawn, river and jungle |
| Power runes | River power rune call, mid and supports by default |
| Wisdom runes | Call before each wisdom rune spawn for offlane and supports |
| Lotus pools | Call before each healing lotus is ready |
| Neutral stacks | "Stack now" call at the right second of the minute |
| Roshan | Minimum and maximum respawn window after the kill |
| Aegis | Countdown from pick-up with a warning before it expires |
| Tormentor | Respawn countdown after it falls |
| Enemy glyph | Shows when the enemy fortification is ready again |
| Your wards | Time left on each observer and sentry you placed |
| Shrines | Ready timer for supports |

## 🔔 Calls and Hints

| Event | Example call | When |
|---|---|---|
| Runes | "Bounty runes in twenty." | 20 s before spawn |
| Stack | "Stack the ancients now." | On the stacking second |
| Roshan | "Roshan can be up." | Start of the respawn window |
| Aegis | "Aegis expires in twenty." | 20 s before it runs out |
| No TP | "No TP. Enjoy the walk." | At most twice a game |
| Draft | Counter picks for your role | While the draft is live |
| Items | Items that win more right now | During the match |
| Skills | Next skill most good players take | On every level-up |

## ⚙️ Settings

| Setting | Range |
|---|---|
| Role | Carry, Mid, Offlane, Soft Support, Hard Support |
| Timers per role | On / off for every timer and every role |
| Overlay corner | Any of the four corners |
| Offset, scale, opacity | Free values, live preview |
| Voice | 8 voices |
| Call lead time | 20 s by default |
| Spoken jokes | On / off |
| Hotkeys | Any free combination, keys Dota needs are blocked |
| Update check | Hourly while running, or off |
| Game-feed logs | Off by default, on for bug reports |

## 🖼️ Screenshots

| | |
|---|---|
| <img src="docs/01-live-overlay.png" alt="Live overlay with match timers"> <br> **Live Overlay.** Every timer, the corner preview and the latest calls. | <img src="docs/02-setup.png" alt="Setup page"> <br> **Setup.** Game feed, launch option and stats token at a glance. |
| <img src="docs/03-on-screen.png" alt="On screen settings per role"> <br> **On Screen.** Timer switches per role, position and behaviour. | <img src="docs/04-voice.png" alt="Voice settings"> <br> **Voice.** Eight voices, lead time and sample calls. |
| <img src="docs/05-draft-helper.png" alt="Draft helper"> <br> **Draft Helper.** Strong picks against the enemy draft and lane win rates. | <img src="docs/06-item-skill-hints.png" alt="Item and skill hints"> <br> **Item & Skill Hints.** What wins more right now and the next skill. |
| <img src="docs/07-hotkeys-updates.png" alt="Hotkeys and updates"> <br> **Hotkeys & Updates.** Rebind keys, check updates, see what's new. | |

## 📦 Releases

| Version | Highlights |
|---|---|
| 0.4.1 | Hourly update check, stats token check, strong picks before the draft, rebuilt Customize, hide hotkey |
| 0.4.0 | One-click Dota setup, one-click signed updates |
| 0.3.0 | Normal Windows setup with Start menu entry, What's new window, Report a problem |
| 0.2.0 | Update notice, game-feed logs off by default |
| 0.1.0 | First version: map timers, voice calls, level-up and item hints, draft helper |

## ❓ Common Questions

**Is this a cheat? Can I get banned?**
Wardcall only listens to Game State Integration, the feed Dota 2 sends to apps you allow. It never reads game memory, never touches game files and never sends clicks or key presses. Nobody outside Valve can promise anything, but it does nothing anti-cheat looks for.

**The overlay does not show up in game.**
Switch Dota 2 to **Borderless Window**. Exclusive fullscreen draws over every overlay.

**The status card stays yellow.**
Make sure `-gamestateintegration` is in the Dota 2 launch options and restart the game. Then press **Set up Dota** once more.

**Do I need the STRATZ token?**
Only for the draft helper and the item and skill hints. Timers, voice calls and jokes work without it. The token is free and stays on your PC.

**Does it work in Turbo or custom games?**
Timers follow the real match clock, so they work in All Pick and Turbo. Custom games may use different rules.

**Does it send my data anywhere?**
There is no account and no server of its own. Online it only talks to STRATZ with your token, Valve's image server for hero and item pictures, and the update check, which you can turn off.

## 🧱 Known Limitations

- Windows 10 and 11 only.
- Does not draw over exclusive fullscreen.
- Draft helper and hints need a free STRATZ token and an internet connection.
- Enemy timers such as Roshan start when the kill shows up in the game feed. Events that the feed does not report have to be started with a hotkey.
- Voice calls are English only.

## 🛠️ How It Works

Dota 2 can push its match state to local programs through Game State Integration. Wardcall places a small config file in the game's `cfg\gamestate_integration` folder, and from then on Dota sends the match clock, your hero, items, wards and the draft to a tiny local listener about ten times per second. A timing engine turns that clock into rune, lotus, stack, Roshan, Aegis, Tormentor and glyph timers, filters them by your role and hands them to a transparent, click-through window that sits on top of the game. Voice calls are short clips that ship with the app and play locally. For the draft helper and hints, Wardcall asks STRATZ for recent high-rank win rates with your own token and caches the answer for the match. Nothing is injected into the game process.

## 📄 License

MIT. See [LICENSE](LICENSE).

---

Third-party tool, not affiliated with Dota 2 developers. Using it may violate the game's Terms of Service. Use at your own risk.

SEO keywords: dota 2 overlay, dota 2 timer app, dota 2 rune timer, roshan timer dota 2, dota 2 stack timer, dota 2 draft helper, dota 2 counter picks, dota 2 item build helper, dota 2 skill build, dota 2 game state integration, dota 2 voice alerts, dota 2 lotus timer, dota 2 tormentor timer, dota 2 ward timer, dota 2 helper windows
