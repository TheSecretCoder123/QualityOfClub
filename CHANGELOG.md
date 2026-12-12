# Changelog

Changes in this fork relative to [GeneralKakyoin/QualityOfClub](https://github.com/GeneralKakyoin/QualityOfClub).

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

### Known issues
- `index.ts` hooks a game function `Relog` that does not exist, which logs a "Function Relog to be patched not found" error on load. It has no other effect.
