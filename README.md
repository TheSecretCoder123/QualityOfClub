# Quality of Club (QoC)

A quality-of-life extension for **Bondage Club**, built with TypeScript, `esbuild` and `zois-core`.

> **This is a maintained fork** of [GeneralKakyoin/QualityOfClub](https://github.com/GeneralKakyoin/QualityOfClub), which has had no updates since v1.0.21 (October 2026). It keeps QoC working on current Bondage Club releases (R134 and later) and restores the chat window resizer. Changes are offered back to the original as pull requests. See [CHANGELOG.md](CHANGELOG.md) for what differs.

---

## Installation

Load **one** copy of QoC only. The original and this fork register under the same mod name, so disable the original first.

- **Tampermonkey / Violentmonkey:** open [`qoc.user.js`](https://raw.githubusercontent.com/TheSecretCoder123/QualityOfClub/main/qoc.user.js) and your userscript manager will offer to install it. It updates itself from this repository.
- **FUSAM or another mod loader:** add this as a custom script URL:
  ```
  https://thesecretcoder123.github.io/QualityOfClub/bundle.js
  ```
- **Bookmarklet:** create a bookmark whose URL is the contents of [`qoc.bookmark.js`](qoc.bookmark.js), then click it while on Bondage Club.
- **Console:** on Bondage Club, open the browser console and run:
  ```javascript
  let s = document.createElement("script");
  s.src = "https://thesecretcoder123.github.io/QualityOfClub/bundle.js";
  document.head.appendChild(s);
  ```

### Switching from the original

Your settings carry over. QoC stores them on your Bondage Club account under `ExtensionSettings.QOC`, and this fork uses the same key and mod name, so rules, roles and preferences are picked up as they are.

---

## Features

### Addon Inspector and Policy

- **Profile button:** a shield button in the menu on a character's profile opens the Addon Inspector for that player.
- **Self view:** your loaded addons, the rules that apply to you, your consent settings and how missing addons are loaded.
- **Target view:** ask another player running QoC for their loaded addons and versions, and check them against their rules.
- **Mandatory and forbidden addons:** authorised roles can require addons or forbid conflicting ones, from a catalogue of community addons (including the FUSAM manifest) or custom entries.
- **Remediation:** missing mandatory addons can be loaded silently, after a prompt, or not at all, and violations can trigger a toast, a room warning, a lockout overlay or leaving the room.
- **Authority and roles:** BCX-style owners and mistresses, with per-action permission levels.
- **Consent first:** you choose who may view or change your settings, from owner only to anyone in the room, or nobody.
- **Server persistence:** settings are saved to your Bondage Club account, so they follow you across browsers and devices.

### Chat Window Resizer

Off by default. Turn it on under **Club Settings → Extensions → Quality of Club → Chat Window Resizer**.

- Give the room picture 50% to 80% of the screen with a slider or presets (50/50 to 80/20), and the chat panel narrows to match.
- Characters spread out on a single line across the wider picture and stay clickable across all of it.
- In a chat room, drag the divider between picture and chat to resize, and double-click it to reset to 50/50.
- Applies to the normal character view. The map view keeps Bondage Club's own split and drag bar.
- The split is saved per device.
- **Chat text size:** a five-step slider from Very Small to Very Large scales the chat messages and the typing box. Large is the game's own size. It works whether or not the split resizer is on.

### Settings

Everything is under **Club Settings → Extensions → Quality of Club**.

---

## Building

```bash
pnpm install
pnpm run build
```

This writes `dist/bundle.js` and regenerates the loaders (`qoc.user.js`, `qoc.bookmark.js`). Every push to `main` is built by GitHub Actions and published to GitHub Pages from the `gh-pages` branch.

For local testing, `node ./scripts/dev.mjs` serves `dist/` at `http://localhost:8000/bundle.js`.

## Project structure

```
QualityOfClub/
├── package.json                  # Dependencies (zois-core, bc-stubs, lucide, esbuild)
├── scripts/
│   ├── build.mjs                 # esbuild bundle and loader generation
│   └── dev.mjs                   # Local dev server with CORS
├── qoc.user.js                   # Userscript loader (generated)
├── qoc.bookmark.js               # Bookmarklet loader (generated)
└── src/
    ├── index.ts                  # Bootstrap and lifecycle hooks
    ├── constants.ts              # Mod identity and layout constants
    ├── modules/
    │   ├── authority.ts          # Roles and permission checks
    │   ├── chatResizer.ts        # Chat window resizer
    │   ├── compliance.ts         # Rule evaluation and violation actions
    │   ├── fusamManifest.ts      # Addon catalogue
    │   ├── modDetection.ts       # Loaded addon detection
    │   ├── networkSync.ts        # Requests and responses between players
    │   ├── profileButton.ts      # Profile screen button
    │   ├── settingsMenu.ts       # Extensions menu registration
    │   └── storage.ts            # Settings storage and server sync
    └── subscreens/               # Settings and inspector screens
```

## Credits and licence

Quality of Club was created by GeneralKakyoin (Matti). This fork is maintained by TheSecretCoder123. Released under the MIT licence, see [LICENSE](LICENSE).
