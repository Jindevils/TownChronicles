<p align="center">
  <img src="docs/logo_circulo.png" width="160" alt="Town Stories">
</p>

<h1 align="center">Town Stories</h1>

<p align="center">
  <b>A living diary of your town in The Sims 3.</b><br>
  Follow the Sims you choose and see everything that happened to them, even while you are playing someone else.
</p>

<p align="center">
  🇺🇸 <b>English</b> · 🇧🇷 <a href="README.pt-BR.md">Português</a>
</p>

> **Download:** [latest release](https://github.com/Jindevils/TownChronicles/releases/latest) (version 0.38.1): the launcher, or the two files for manual install.
> Formerly called **Town Chronicles** and, before that, **Sim Tracker**.

## What it is

Your town lives on its own: Sims date, marry, move, change jobs, have kids and pass away while you are busy elsewhere. **Town Stories** records all of it with the in-game date and time and shows it in its own panel, styled after the Sims 3 interface and framed like your Sim's smartphone. It works with whatever moves your town: the game's own story progression (the "Story Progression" option in the game settings) or the NRaas StoryProgression mod. It opens with a keyboard shortcut, without leaving the game, and also adds a few new things to do in town: a mayor and elections, rumors, a dating app, skill classes and the lottery.

![Town news](docs/en/cidade.png)

## Features

**Town news**
- Pick which Sims to follow, from any household in town, or follow a whole household.
- Every in-game hour the mod checks what changed and turns it into story cards: dating, engagements, weddings, breakups, love triangles, pregnancies, births (including a baby outside the marriage), adoptions, jobs, promotions, firings (with the reason), retirement, moving, travel, aging, deaths (with the cause), maxed skills, skill challenges, new traits, fulfilled lifetime wishes, best friends and enemies.
- Two columns side by side: your tracked Sims and the whole town. Related events are merged (the couple who got married, the baby's parents, the family that moved), and every event type has several phrasings so the feed never feels repetitive.
- Filters by event type, period, life stage and group; reminders ("tell me when Agatha's family has a baby"); story missions you set for a Sim; heirs suggested when a tracked Sim dies.
- The open panel refreshes live when something happens.

**Town newspaper**

A daily gazette with the headline of the day, the town's highlights and an obituaries section, written only from what really happened.

![Town newspaper](docs/en/jornal.png)

**My family**
- The household you are playing, with each Sim's profile: life stage, job, address, bio, traits, likes, zodiac sign and the people who matter to them.
- **Secrets:** traits and likes stay hidden until your household discovers them in game.
- A memory album (the big moments of the Sim and their family, with the game's moodlet frames), a diary you write yourself, love life, missions, a piggy bank with where the money went, a skill journal with the game's own skill challenges, and achievements.
- Click an address or **Go to** and the game camera flies to the house or the Sim.

![My family](docs/en/minha-familia.png)

**Residents**

A welcome sign with the town's numbers, the families as houses on a map, this week's top stories and Sims worth following. Search, filters, favorites and any resident's full profile and family tree.

![Residents](docs/en/moradores.png)

**City Hall** 🏛️

The town gets a mayor. Residents in the political career run for office with campaign promises; everyone votes based on friendships, traits and the promises; your family votes by phone, by mail or right in the panel.
- Decrees and laws with real effects in game (taxes, weekend festival, curfew, baby bonus, minimum wage, clinic, fitness…), plus referendums.
- Approval rating, petitions and impeachment, scandals, a city treasury, crises (strikes, potholes, a heatwave, a pile of garbage all over the park) and residents knocking on the mayor's door with requests.
- If someone in your family becomes mayor, you sit at the desk: sign or veto laws, answer requests, handle crises, defend yourself from a petition.

![City Hall](docs/en/prefeitura.png)
![Campaign](docs/en/campanha.png)

**Gossip & rumors**

Spread a rumor (true or false) about someone in town and see whether it sticks, flops or blows up in your face. Pay to bury a scandal, get a phone call when someone spreads one about your family, and confront them. The game's own gossip shows up too.

![Gossip](docs/en/fofocas.png)

**Sinder** ❤️

A dating app inside the panel: pick a single Sim, choose the traits and likes they want, and swipe through compatible residents and visitors. Profiles may **lie** about traits you haven't discovered yet. Like someone and the two meet; ask them out and they call your Sim.

![Sinder](docs/en/sinder.png)

**Skill school**

Every skill class in town on one board: book a class and your Sim goes to the building by themselves; repeat classes up to level 5, with a daily discount.

![Skill school](docs/en/escola.png)

**Lottery**

Buy lottery tickets for your family without going to the store (needs the Into the Future expansion), with the odds of each prize, past results and the town's winners. Residents play too.

![Lottery](docs/en/loteria.png)

**The phone**

The panel folds into your Sim's smartphone, in the case they use. It stays tucked at the edge of the screen, slides up when you hover over it and buzzes with the headline when there is news. Inside it there is a quick version of every tab, plus the phone apps: call or text contacts, services, cameras, cases.

<p align="center">
  <img src="docs/en/celular.png" width="280" alt="Phone">
</p>

**The bar at the top of the screen**

A small bar at the top of the game screen, with one bubble per tab. Click one and a quick version of that tab opens right below it, without opening the panel window; the logo opens the full panel. Keep it full, shrink it to just the logo and the news count, or turn it off, and hide the phone if you'd rather use only the bar.

**And more**
- Compare two Sims side by side.
- Export a Sim's story as a short narrative.
- New moodlets with the game's own icons, and the game's interface sounds.
- Three looks (Sims 3, light and dark), adjustable size and configurable shortcuts.
- Turn features you don't want (City Hall, rumors, phone calls, lottery, Sinder, school…) off in the settings.
- English and Portuguese, with language files anyone can translate.

## How it works

Two parts, installed together:

| File | Where | What it does |
|---|---|---|
| `TownStories.package` | `Documents\Electronic Arts\The Sims 3\Mods\Packages\` | Script mod: reads the game data, records events, runs City Hall, rumors and the rest, and stores everything in your save. |
| `TownStories.asi` | `The Sims 3\Game\Bin\` (needs a 32-bit ASI loader) | Watches the keyboard shortcuts and opens the panel in its own window over the game. |

- Default shortcuts: **Ctrl+Shift+T** opens the panel and **Ctrl+Shift+N** opens the phone (both can be changed in Settings).
- Tracked Sims, history, notes, groups, diary and City Hall live **in your save** and survive saving, quitting, traveling and moving to another town.
- Works with the base game; expansion content only shows up if you own that expansion.
- Plays well with the NRaas suite (StoryProgression, MasterController, ErrorTrap and others).

## Requirements

- The Sims 3, **Steam version 1.67** or **EA App version 1.69**. The same two files work on both.
- A **32-bit** ASI loader for `TownStories.asi` (see below).
- Story progression, either one:
  - **EA's own story progression** (turn on "Story Progression" in the game options): enough for the town to date, marry, have kids, change jobs and move on its own.
  - **NRaas StoryProgression** (optional mod): the town moves more and in more ways, so there is more to tell.
  - With story progression off, the mod still records what happens to your household and to the Sims you interact with.

## Installing with the launcher (easiest)

![Launcher](docs/en/launcher.png)

1. Download `TownStoriesLauncher.exe` from the [latest release](https://github.com/Jindevils/TownChronicles/releases/latest).
2. Close the game and open the launcher. It finds the game by itself (Steam 1.67 and EA App 1.69; if you have both, it installs on both at once) and checks the version, the ASI loader and old copies of the mod.
3. Click **Install**. Updates use the same button.

- Before replacing anything it keeps a backup of the current files and checks every download (SHA-256); if something fails, it puts everything back. **Options** has "go back to the previous version" and "uninstall". Your saves are never touched.
- Old copies (`TownChronicles.*`, `SimTracker.*`) are moved to the backup and removed, so the mod is never loaded twice.
- The **Expansions** tab shows which of your expansions add something to the mod.
- It only downloads the mod files from this page (and the expansion logos from EA's site); nothing from your computer is sent.
- The launcher is new and not signed yet, so Windows SmartScreen or your antivirus may warn about it. You can also install by hand (below).
- You still need the 32-bit ASI loader (next section); the launcher tells you if it is missing.

## Installing the ASI loader

`.asi` files are not read by the game itself: they need a small helper DLL in the game folder, the **ASI loader**. Use **Ultimate ASI Loader** by ThirteenAG.

1. Download it from the official page: https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases. Take the **32-bit (Win32)** file, `Ultimate-ASI-Loader.zip`, **not** the one marked x64. The game is 32-bit, and a 64-bit loader is ignored without any warning.
2. Unzip it. Inside there is a `dinput8.dll`. Rename it to **`wininet.dll`** (this is the name tested with this mod, on Steam and on EA App).
3. Put `wininet.dll` and `TownStories.asi` in the game's `Game\Bin` folder:
   - Steam: `...\steamapps\common\The Sims 3\Game\Bin`
   - EA App: `<your install folder>\The Sims 3\Game\Bin`
4. Start the game.

- **Already use other `.asi` mods** (Sims 3 Performance, ts3native, Apex Radiance, BadgeTracker...)? Then you already have a loader: just drop the `.asi` next to it. Use only **one** loader.
- To check a loader you already have: right-click the DLL → Properties → Details. The product name should say `Ultimate-ASI-Loader-Win32`.
- If `Game\Bin` already has a `d3d9.dll` from another program (for example NVIDIA RTX Remix), don't name the loader `d3d9.dll`; `wininet.dll` avoids that clash.

## Installing the mod by hand

Download `TownStories.package` and `TownStories.asi` from the [latest release](https://github.com/Jindevils/TownChronicles/releases/latest).

1. Close the game.
2. Make sure your Mods folder is set up for script mods (`Resource.cfg` in `Documents\Electronic Arts\The Sims 3\Mods`).
3. Put `TownStories.package` in `Documents\Electronic Arts\The Sims 3\Mods\Packages` (any subfolder works). Keep only **one** copy, and delete old `TownChronicles.package` / `SimTracker.package` files.
4. Put `TownStories.asi` in `Game\Bin`, next to the ASI loader, and delete an old `TownChronicles.asi` or `SimTracker.asi` there. If you have the game on Steam and on the EA App, put it in both `Game\Bin` folders.
5. **Always install the two files together.** On the EA App version, the `.package` without its `.asi` can close the game when a save loads.
6. Load a save and press **Ctrl+Shift+T**.

To uninstall: close the game and delete the `.package` and the `.asi`. Your save keeps working.

## Also by the same author

[TS3Notifications](https://github.com/Jindevils/TS3Notifications): a notification drawer that keeps every notification of your game in one list. Independent from Town Stories; use one, the other or both.

---

<sub>Screenshots use sample data from the panel preview. The Sims 3 is a trademark of Electronic Arts; this is an unofficial fan-made mod.</sub>
