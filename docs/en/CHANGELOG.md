**English** · [한국어](../ko/CHANGELOG.md) · [日本語](../ja/CHANGELOG.md) · [中文](../zh/CHANGELOG.md)

# Changelog

Notable changes in public releases of Ancestor's Map. Versions use `major.minor.patch`; dates are calendar dates in Korea (UTC+9).
This follows the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format, using New features, Improvements and Bug fixes.

There were no public releases for 1.0.0, 1.0.1 or 1.1.1; 1.0.2 was the first public release.

## [1.9.3] - 2026-12-29

### New features
- Hero selection area — with large skins whose art spills into neighbouring slots, highlighting, left-click and right-click now all go to the same hero (always on)

### Improvements
- One-handed controls — in combat, press Q / E to cycle through the skills you can use, including Move
- Various logic improvements and bug fixes

## [1.9.2] - 2026-12-22

### Improvements
- Combat numbers — when a target is guarded, the numbers show who is guarding whom
- Various logic improvements and bug fixes

### Bug fixes
- Object counters now include a secret room once its secret door has been revealed, even if you haven't entered the room

## [1.9.1] - 2026-12-14

### New features
- Game launch buttons — launch buttons on the candle for each installed version (Steam · No-Steam · GOG); Steam launch options apply

### Improvements
- Curio item row — in the vanilla-style curio window, the other items appear in a small row beside the item slot. Hover to preview, click to use. Items you don't have are marked ✕
- Curio loot display — loot lines show the number of draws (×N)

## [1.9.0] - 2026-12-14

### Improvements
- Vanilla-style UI — overlay tooltips, the mouse cursor and the overall look fit the vanilla game; curio, obstacle, hunger, trap and battle previews appear on the game's own windows or in pop-up windows beside them (on by default)
- Auto Targeting — in one-handed controls, choose whether picking a skill moves the cursor to the first target (off by default)
- Curio item order — curio windows start with the carried item most likely to give a good result
- Trinket Presets — more stable trinket preset logic
- Farmstead advance — in one-handed controls, the Farmstead's advance button can be pressed with D + Space

### Bug fixes
- With mods that add trinket slots, using a trinket preset stopped equipping partway
- Trinket presets did not work on the provisions screen
- While a trinket preset was equipping trinkets, the mouse lock could be released partway
- In Farmstead battles, retreating always succeeds but was shown with a retreat chance and as able to fail

## [1.8.5] - 2026-12-11

### New features
- Previous skin — right-click the skin button in the hero window to go back one skin (left-click still goes forward)
- Full-Light Colours — keeps the screen's colours at full light regardless of the current torch level (off by default)
- High-resolution skins — sharper skins with less jaggedness

### Improvements
- With "Map" turned off in the overlay settings, the vanilla map can be used together with the object counters
- Even with Curio previews off, quest objective curios are told apart from ordinary curios
- Roster quick navigation — the category markers on the scrollbar no longer vanish as easily when you only swap expedition party members

### Bug fixes
- Trinket presets stopped working because a tutorial window was falsely detected

## [1.8.0] - 2026-12-08

### New features
- Torch hotkeys (always on) — Shift + T lowers the torch, Shift + Ctrl + T snuffs it
- One-handed controls — play expeditions from the keyboard (combat, room movement, curio · obstacle · trap cards, the loot window, camping, inventory, abandon / complete expedition prompts), alongside the usual mouse controls (on by default)
- Roster quick navigation — a scrollbar beside the hero roster in the Hamlet and on the embark screen (Home · End · Page Up · Page Down), with a tick and a badge for each group when the roster is sorted by level or class

### Bug fixes
- Skin Spine Separation not applying while camping
- Auto torch with Darkness (0) kept could use food by mistake when entering camp

## [1.7.4] - 2026-12-02

### Improvements
- In-app screen guide (question-mark button) taken down while a new guide is prepared

### New features
- DD1 Mod Manager language pack (Korean, Simplified Chinese, Japanese) now ships with each release as a separate download

## [1.7.3] - 2026-12-01

### Bug fixes
- Skin Spine Separation not applying in the Shard Mercenary status panel ([#7](https://github.com/Eolaloe/DD-AncestorsMap/issues/7))
- Skin Spine Separation not applying to hero sprites in the app's tooltips and cards

## [1.7.2] - 2026-11-25

### Improvements
- Class portrait draw order adjustment on class trinkets
- Option to hide class portraits on class trinkets

## [1.7.1] - 2026-11-24

### Improvements
- Item value label position fix

## [1.7.0] - 2026-11-24

### New features
- Trinket Sort — a round button under the trinket inventory header opens a stat list; pick a stat (attack, defense, healing, stress, status chance and resistance, exploration) to sort your stored trinkets by it
- Class portraits on class trinkets — class-specific trinkets show their class portrait in the trinket inventory
- Skip Narration — on boss and story quests, the loading screen no longer waits for the Ancestor's narration to finish (on by default; Town settings › Other)

### Bug fixes
- Various bug fixes and logic improvements

## [1.6.2] - 2026-11-20

### New features
- Virtue : Affliction ratio — change the base affliction chance of the stress check in steps of 5 (expedition side panel › Combat › Other). Click the numbers to return to the game value; the original value is restored when the app closes

### Improvements
- Skin Spine Separation — guild header image split per skin (status panel background)

### Bug fixes
- With a very large number of mods (e.g. dozens to hundreds of class mods), auto-purchase, inventory stacking and inventory sorting stopped working ([#5](https://github.com/Eolaloe/DD-AncestorsMap/issues/5)). The game already loaded them; the app failed to read the full item list
- On a PC with several Steam accounts that have save slots with the same number, the app could not recognize the loaded save, or kept reading the other account's save until restart. It now picks the save of the Steam account that is logged in
- When the save's mod list still held old mod titles (e.g. after renaming mod folders), inventory stacking was locked for every item. The app now reads the mods the game actually loaded
- Other bug fixes and logic improvements

## [1.6.1] - 2026-11-15

### Bug fixes
- Hide the Butcher's Circus disappeared from Town settings › Other (and stopped working) on Steam when the Circus DLC was disabled, even though the Circus icon still shows in town

## [1.6.0] - 2026-11-14

### New features
- Skin Spine Separation — use skin mods with different spines (skeletons) on the same class at the same time, applied automatically while the app runs
- Inventory Stacking — change how many of each item stack in one slot, for base game and mod items
- Disable Courtyard Town Event — stops the recurring stress event that replaced other town events after the Courtyard opens (on by default; Town settings › Other)
- Auto-collect Journals — journal pages are registered as soon as they drop as loot (on by default; Town settings › Other)
- Expedition Level Limit — Default · Relaxed (one tier) · Removed

### Bug fixes
- Various bug fixes

## [1.5.3] - 2026-11-14

### Improvements
- Frame limit notice now has a "Don't show this again" checkbox — once checked, the notice no longer pops up. The red status line in the app info card stays

## [1.5.2] - 2026-11-12

### New features
- Frame limit notice — if the game runs without a frame limit (vertical sync off), the app shows a notice with the GeForce or Radeon setting to turn it back on and a button that opens your graphics control panel
- Death's Door death chance — when an enemy targets a hero at Death's Door, the death chance shows above that hero in place of the damage. The status columns above each character also show the chance of dying to upcoming damage over time this turn

### Improvements
- Overlay drawing is back on the GPU — the CPU drawing from 1.5.1 made animations stutter. Heavy overlay lag on high-end PCs comes from the game's vertical sync being forced off; keep it on (the game's default)
- Burn now shows one line per effect, with chance and amount, like Blight and Bleed

### Bug fixes
- Fixed quest objective info and pathfinding for quests that start with a quest item (such as the Courtyard)
- Fixed missing curio images for some curios, including those in the Ruins tutorial
- Various bug fixes

## [1.5.1] - 2026-11-12

### Improvements
- The overlay no longer stutters on high-resolution, high-end PCs when the game runs without a frame limit — the overlay now draws without waiting for the GPU
- Lower CPU use while the map is shown
- Info cards in overlay mode now keep the same size relative to the game, regardless of Windows display scaling

### Bug fixes
- Various bug fixes

## [1.5.0] - 2026-11-12

### New features
- Added support for the GOG version of the game

### Improvements
- Combat numbers now follow the game's own calculations more closely — most approximate (≈) values are now shown as exact values (critical follow-up effects, turn order with Daze, horror ticks, buff steals, and more)
- The activity log's text entries have been removed — the log tab now shows meters for your last 10 expeditions (meters and combat numbers are unchanged)
- Removed the AI odds (chance to use a skill / target a hero) from enemy cards in window mode
- The app now shows a notice right away when it can't run because of the game version, a 32-bit game, or permissions

### Bug fixes
- Various bug fixes

## [1.4.0] - 2026-11-06

### New features
- Added support for game version 28385 (Steam and DRM-free), with continued support for older game versions
- Calculations for new game versions now include combat rules added in the Modding Update (effect chance modifiers, critical damage, healing received, Daze, forced resistance checks, effect target conditions, skill locks, and more)

### Improvements
- Map bottom bar auto-hide: now opens after hovering over the map’s bottom-left corner for 0.5 seconds (no longer pops up when clicking near the bottom of the map)
- Code structure improvements and optimizations

### Bug fixes
- Various bug fixes

## [1.3.6] - 2026-11-04

### Improvements
- The overlay no longer covers in-game tooltips
- Secret rooms you can enter and ones you cannot yet enter now use different icons
- Traps revealed by scouting and unrevealed traps now use different icons

### Bug fixes
- Fixed a bug in speed settings
- Fixed room moves being attempted while camping
- Fixed torch info and other unneeded overlays staying visible while camping

## [1.3.5] - 2026-11-02

### New features
- **Room transition speed**: added a separate speed setting, up to 4×. Also speeds up the walk into a room, then returns to your normal forward movement speed
- **Scouting effects and automatic map switching**: automatically opens the map when scouting begins, with an expanding wave and tile reveal animations. Available in both window and overlay modes
- **Curio preview toggle** (curio icon below the map): hides details of curios you have not reached yet, along with their entries in the supply tally. Works independently of the full-map toggle
- **Map bottom bar auto-hide** (overlay only): the fifth map button toggles auto-hide for counters and supply totals. Hover near the bottom edge to slide the bar into view; a small gold handle marks it while hidden
- **Town settings**: options to hide the Butcher’s Circus icon or the trinket preset panel, and to automatically close the trinket inventory and hero window after applying a trinket preset

### Improvements
- Town overlays now follow screen fades. Dungeon torch and scouting information follows the game HUD’s visibility, and the curio auto-switch toggle follows its hero’s health bar
- Added battle, curio, trap and hunger-tile options to the overlay settings panel, linked to the existing map toggles

### Bug fixes
- Various bug fixes

## [1.3.3] - 2026-11-02

### Improvements

- Minor UI layout adjustments

## [1.3.2] - 2026-11-01

### New features

- **Building navigation**: press Q / E or use the new buttons in a building window to switch to the previous or next building. Locked buildings are skipped, and the buttons follow the window's opening and switching animations.
- **Auto-switch at curios**: if your party includes an Antiquarian or a modded hero with bonus curio loot, the app selects that hero just before a curio that can yield loot. Turn it on or off beside that hero's health bar during exploration.
- **Speed settings (speed multipliers)**: the first button in the overlay side panel lets you adjust forward movement, backward movement, combat and scouting speeds separately. Reset or close the app to restore the original values.

### Improvements

- **Enemy spoiler controls**: when you hide enemy information using the battle icon below the map, enemy groups in newly spawned corridor battles also stay hidden until you encounter them, even in corridors you have already visited.
- **Trinket presets**: after applying a preset, the cursor moves to the trinket bag's close button.
- **Town meter**: opens briefly when you enter town, then folds to its header.
- **Auto torch**: if you select **Black as Pitch (0)**, it returns to the setting you used before that selection when the expedition ends.
- Minor UI adjustments.

### Bug fixes

- Various bug fixes.

## [1.3.0] - 2026-10-30

### New features

- **Party & trinket presets**: arrow button next to the first roster row on the quest select screen. Works with modded heroes and extra trinket slots. Suggested order: pick the quest → party preset → trinket preset
- **Random party**: dice button
- **Party name combos**: shows which named party combinations you have completed
- **Turn order**: switch between the confirmed order and predicted odds (every speed + 1d8 roll combination)

### Improvements

- **Stalling counter**: shows whether the selected skill prevents or triggers reinforcements
- **Overlay mode**: switches on when a save loads (you can still switch back to the standalone window); per-element toggles and a foldable side panel during expeditions
- Patched game executables are recognized
- Clearer notices.

### Bug fixes

- Various bug fixes.

## [1.2.0] - 2026-10-27

### New features

- Added **overlay mode**: the app draws its information right on the game screen, laid out like the game's own UI. Toggle it with <code>[ &#96; ]</code> or the diamond button (formerly "Hide screen").

### Bug fixes

- Various bug fixes.

## [1.1.4] - 2026-10-24

### New features

- Added info for skills that transfer specific effects.

### Improvements

- Added support for a tall, narrow add-on window layout.

### Bug fixes

- Various bug fixes.

## [1.1.3] - 2026-10-23

### Improvements

- The battle screen now shows the name of the selected skill with its icon above the center mark.
- Skills that push or pull an ally now show the move chance and destination rank above that ally.
- Auto torch use: Hover a light level on the bar to see that level's effects.

### Bug fixes

- Fixed dead heroes staying in the Heroes table.
- Fixed disease chances showing on heroes with the Crimson Curse. They can't catch other diseases, so it now shows 0%.
- Fixed stuttering when turns change in battle.
- Fixed enemy action prediction and some other calculations to match the game.

## [1.1.2] - 2026-10-21

### New features

- Riposte preview: On the battle screen, targets that will riposte show their riposte damage, hit, crit and effects below the attack numbers. The numbers stay on screen while the attack plays out.
- Auto torch use: Pick a light level on the bar above the light info, and the app lights a torch for you whenever the light drops below it while exploring. Pick Black as Pitch (0) to keep the light at 0 instead, even in battle.
- Ambush chance at camp: While camping, the scouting line shows the chance of a nighttime ambush. When a flashback battle, such as the Shieldbreaker's, is coming instead, it tells you that.

### Improvements

- Your settings are now saved.

### Bug fixes

- Fixed some calculations to match the game.

## [1.1.0] - 2026-10-17

### New features

- Battle screen: The map area turns into a battle screen during battles. It shows damage, hit, crit and effect chances for each target of your skill, the enemy's chosen skill and target, status durations and DoT damage.
- Pick from the card: Click a row on a curio, obstacle or hunger card to make that choice in the game.
- Traps: Exploring stops in front of scouted traps, and you can pick a hero on the trap card to disarm.
- Inventory sort and sell values: Press [I] while exploring to sort your inventory. Hover over the app's bag icon to see sell values.
- Your default party order is restored after each battle (toggle with the Party button).

### Improvements

- The screen guide has been rebuilt.

### Bug fixes

- Fixed trinket and quirk buff numbers not matching the game.
- Fixed colored keywords in game text losing their color.
- Fixed mod text sometimes showing in the wrong language.

## [1.0.8] - 2026-10-12

### New features

- Auto-buy: click a row in the supply table twice and the app clicks the store for you to buy up to the recommended amounts. Extras are sold back, free supplies from heroes are left alone, and your slots are tidied into store order afterwards. With The Crimson Court, it also packs blood for each cursed hero in the party (1 for Short, 2 for Medium, 3 for Long, 4 for Exhausting per cursed hero), leaving in the Estate the blood that heroes waiting in town need.

### Improvements

- The supply table now supports the Courtyard Plus, Farmstead Plus, Sunward Isles, Vermintide and The Fiend Festival mods. Their dungeons only show up when the mod is enabled. (These are estimates worked out from each mod's dungeon generation rules and curio weights, so they may not be exact.)
- On the provisioning screen, the quest you picked is highlighted and its dungeon moves to the top of the table.

### Bug fixes

- Debug F6 (reset stress) no longer counts as stress healing in the meter.
- Fixed some skill icons not showing for modded classes.
- Fixed extra blank space beside some hero sprites (Arbalest, Shieldbreaker).

## [1.0.7] - 2026-10-09

### New features

- You can now hide info the game doesn't give you. Click the battle or hunger icon in the bottom row.
  - Battle: special encounter locations and enemy lineups on tiles you haven't visited.
  - Hunger: hunger tiles on the map.
  - These settings work independently of "explored only" and persist between sessions.

## [1.0.6] - 2026-10-07

### New features

- Added a party-wide cumulative meter in town (counts expeditions from this update onward).
- Hover over a portrait in the hero table to see the hero's appearance, gear levels, combat skill levels and camping skills.

### Improvements

- The final meter is now shown at the bottom of the expedition log when an expedition ends.

## [1.0.5] - 2026-10-05

### Improvements

- A Shambler summoned at an altar now shows the Shambler marker on the map.

### Bug fixes

- Fixed combat cards not showing after some heroes died during an expedition.

## [1.0.4] - 2026-10-05

### Bug fixes

- Fixed a hero sometimes missing from the combat bar early in a new campaign (e.g. Dismas in the tutorial).

## [1.0.3] - 2026-10-05

### New features

- **Room travel from the app map**: click a connected room to move there in the game.
- **Obstacle card**: when you interact with an obstacle, shows the cost of clearing it by hand and the supplies needed to remove it.

### Bug fixes

- **More accurate expedition meter**
  - Riposte damage and kills now count for the hero who riposted.
  - Bleed, blight and burn damage and kills now count for the hero who applied them, including burn spread by Wildfire and Controlled Burn.
  - Heal over time now counts for the healer, even when it ticks in corridors.
  - Fixed the final blow on the last enemy sometimes going uncounted.
- Fixed enemy lineups missing from map tiles for encounters added by mods.

## [1.0.2] - 2026-10-04

### New features

- **New version notice** — Checks this repository for the latest release on launch and shows a notice when a new version is available. Click the signature at the top left for app info and manual update checks. It does not download or replace files automatically.
- **Screen guide** — The question-mark button at the top right explains each screen step by step.

### Bug fixes

- Various fixes, including combat-card light modifiers and expedition meter attribution.

[1.3.3]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.3.3
[1.3.2]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.3.2
[1.3.0]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.3.0
[1.2.0]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.2.0
[1.1.4]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.1.4
[1.1.3]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.1.3
[1.1.2]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.1.2
[1.1.0]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.1.0
[1.0.8]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.0.8
[1.0.7]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.0.7
[1.0.6]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.0.6
[1.0.5]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.0.5
[1.0.4]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.0.4
[1.0.3]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.0.3
[1.0.2]: https://github.com/Eolaloe/DD-AncestorsMap/releases/tag/v1.0.2
