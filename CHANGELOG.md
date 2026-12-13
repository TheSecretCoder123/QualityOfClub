# Changelog

Changes in this fork relative to [GeneralKakyoin/QualityOfClub](https://github.com/GeneralKakyoin/QualityOfClub).

## 1.3.0 (December 2026)

### Removed
- **Chat Window Resizer and chat text size.** These moved to a separate add-on, [Better Chat](https://github.com/TheSecretCoder123/BetterChat), which also adds a whisper panel with a tab for each person. Better Chat picks up the split and text size you set in QoC the first time it runs. QoC no longer touches the chat room at all, and its settings page and overview card point to Better Chat instead. Run both if you want QoC's addon inspector and the chat features.

## 1.2.0 (December 2026)

### Added
- **Chat text size.** A five-step slider under **Chat Window Resizer** (Very Small, Small, Medium, Large, Very Large) scales the chat messages and the typing box. Large is the game's own size and adds no styling; the other steps are 0.6x, 0.72x, 0.85x and 1.2x of whichever size is chosen in Bondage Club's own chat settings. Every kind of message stays in proportion, the chat log is re-measured as the typing box changes height, and it works whether or not the split resizer is on. Saved per device.

### Changed
- The resizer no longer shrinks the typing box's font to 0.95x while it is on; the chat text size setting covers this.

## 1.1.2 (December 2026)

### Fixed
- **Chat room top menu (Chat Window Resizer).** With a narrow chat, the resizer wrapped the menu onto a second row inside Bondage Club's fixed one-row height, which gave it a scrollbar. The menu now grows to a second row when it needs to, each button keeps Bondage Club's height, and the chat log is re-measured so it starts below the menu.
- **"Function Relog to be patched not found" error on load.** QoC hooked a game function that does not exist, which also stopped its "loaded" message and toast from appearing. The hook is removed: relogging goes through `LoginResponse`, which QoC already hooks to reload settings.
- **Settings page layout.** The "Current System Overview" card was positioned with CSS variables that are never set, so it did not appear. It is now placed like the other controls and follows window resizes. The Source Code and Report Issues buttons no longer clip their text and no longer overlap the version box.

## 1.1.1 (December 2026)

### Changed
- **Chat Window Resizer layout.** The resizer used to put every character on one line, so a busy room shrank everyone (ten characters at a 70% split were drawn at about a third of full size). It now tries one to four rows and uses whichever draws the characters largest: a busy room gets rows like Bondage Club's own two rows of five, and a quiet room gets one larger row. A shorter last row is centred, and each row gets its own background strip, as Bondage Club draws it.

## 1.1.0 (December 2026)

First release of the maintained fork. Based on the original v1.0.21.

### Fixed
- **Addon Inspector button on profiles (R134).** R134 rebuilt the profile screen (InformationSheet) as HTML laid over the canvas, so the canvas-drawn shield button was hidden and could not be clicked. The button is now added to the profile's own menu bar. Pre-R134 clients still get the canvas button. It is only offered for yourself and online players. Offered upstream as [GeneralKakyoin/QualityOfClub#1](https://github.com/GeneralKakyoin/QualityOfClub/pull/1).

### Restored
- **Chat Window Resizer**, removed in v1.0.21, reworked for R134. Offered upstream as [GeneralKakyoin/QualityOfClub#2](https://github.com/GeneralKakyoin/QualityOfClub/pull/2).
  - Sizes the chat through R134's own split position (`ChatRoomMapViewSetSplitPosition`), since R134 no longer reads `ChatRoomDivRect`.
  - Reapplies the split when switching back from the map view, which resets it.
  - Uses Bondage Club's own click handling on R134.
  - Falls back to Bondage Club's normal layout and drawing when turned off.
  - Hides the divider in the map view, over dialogs and outside chat rooms.
  - Saves the split once at the end of a drag or slider move, instead of on every mouse movement.

### Changed
- `bc-stubs` updated from 132.0.0 to 134.0.0 (type definitions only).
- The userscript, bookmarklet and GitHub Pages build load from this fork. The userscript is named "Quality of Club (TheSecretCoder123 fork)" so userscript managers keep it separate from the original.
- The mod's repository link points to this fork.
