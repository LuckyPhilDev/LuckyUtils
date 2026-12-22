## [Unreleased]

### Added
- `LuckyUI.CreateTextArea(parent, width)`: the scrolling multi-line text box the share and bug report windows use, for any window with text to copy out or paste in.

### Improved
- Every rich settings row takes `note`, `requires`, `disabled`, `image` and `warningLevel`. Sliders, buttons and multi-selects used to ignore some of them.

### Fixed
- Closing and reopening the bank straight away no longer queues every bank job twice.
- Moving a window no longer writes to the global `_`, which could interfere with Blizzard's own interface. `VersionGate` MINOR is 38.

## [1.24.2] - 2026-12-04

### Added
- `g:Color{ ... }` row: a swatch in the checkbox column that opens the colour picker for an `{ r, g, b }` value, store-bound with `key`. `VersionGate` MINOR is 37.

### Improved
- Rich settings rows share one text column: slider, select, multi-select and button rows start where toggle labels do, past the checkbox.
- `MultiSelect` uses the modern dropdown, matching `Select`, shows NEW and WIP badges, and takes a `width`.
- `Select` with `newLine` puts its dropdown under the label, like a slider, instead of right-aligned.
- Rows nest to any depth: a child of a child indents another step, and each level's rule runs unbroken down the rows it covers.
- A row under a parent that shows NEW no longer shows NEW itself.

## [1.24.1] - 2026-12-02

### Changed
- Interface version 120107 added to the `.toc`. `VersionGate` MINOR is 36.

## [1.24.0] - 2026-11-08

### Added
- `LuckyUtils.Game()` names the running client (`mainline`, `forever`, `classic_era`, `mists_classic` and the other Classic flavours), with `LuckyUtils.IsMainline()` and `LuckyUtils.IsForever()` shortcuts, so retail-only features can be switched off on WoW Forever. `VersionGate` MINOR is 35.
- `panel:Refresh()` on a rich settings panel re-reads its controls, for a button that changes values while the panel is open.

### Fixed
- A rich settings row given a strings table made with `LuckyStrings.New` no longer shows red placeholder text for the fields that table leaves out (warning, note, suffix and the like).

## [1.23.7] - 2026-11-01

### Changed
- The Reminders window checks the mouse for dimming every 0.1s once the fade has settled, instead of every frame. `VersionGate` MINOR is 34.

## [1.23.6] - 2026-10-29

### Changed
- Settings panel values, dropdowns, notices, version tags and section rules sit 8px from the right edge instead of 14px. `VersionGate` MINOR is 33.

## [1.23.5] - 2026-10-15

### Added
- Settings rows take `requiresReload = true`. Changing the row offers a reload once its handler has run. `VersionGate` MINOR is 32.

## [1.23.4] - 2026-10-14

### Fixed
- `LuckyItem` no longer errors when loading items on patch 12.x with the game's deprecation fallbacks turned off. `VersionGate` MINOR is 31.

## [1.23.3] - 2026-10-13

### Changed
- Loads on patch 12.1.5 (interface 120105). `VersionGate` MINOR is 30.

## [1.23.2] - 2026-10-07

### Added
- The promo row now includes Lucky's Actionbars and Lucky's Loadouts, and `LuckyPromo:GetIcon` returns their artwork. `VersionGate` MINOR is 29.

## [1.23.1] - 2026-10-05

### Added
- Loads on WoW Forever (interface 16001).

### Fixed
- Leaving a rich settings panel for another page no longer freezes the game. Blizzard unanchors the page as it hides it, and resolving a long group's rows against nothing could stall for over a minute; the page is now re-anchored as it hides. (Thanks for the report Tuulani)
- Opening a settings panel during combat, for example from a minimap click, now waits until combat ends instead of being blocked by the game.
- Rich settings `MultiSelect` re-reads its summary each time the panel opens, so options changed elsewhere no longer show stale text. `VersionGate` MINOR is 28.

## [1.23.0] - 2026-10-02

### Added
- `LuckyInstance.Current()` classifies where the player is as `openworld`, `raid`, `mythicplus`, `dungeon`, `delve`, `battleground`, `arena` or `scenario`, with the instance details. Delves are recognised by difficulty, not `C_PartyInfo.IsDelveInProgress`, which also reports true in delve-like scenarios. Also `LuckyInstance.IsDelve(difficultyID)` and `LuckyInstance.KeystoneLevel()`. `VersionGate` MINOR is 26.
- `LuckyReminders`: a shared Reminders window that opens at login and on entering a rest area. `Register(id, { title, order, rows })` adds a section, `Refresh()` redraws it when rows change, and `AddSettings(group, since)` adds the account-wide timer, dimming and Keep Reminders Open While Resting settings to a rich settings group. A timer of 0 keeps the window up until it is closed, and the window can dim to a chosen opacity after a chosen wait until hovered. `LuckyUI.EnableAutoHide` frames gain `SetAutoHideAlpha(alpha)`, the alpha the frame waits at and its closing fade scales down from. `VersionGate` MINOR is 27.
