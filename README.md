# Quality of Club (QoC)

A quality-of-life extension for **Bondage Club**, built with TypeScript, `esbuild` and `zois-core`.

> **This is a maintained fork** of [GeneralKakyoin/QualityOfClub](https://github.com/GeneralKakyoin/QualityOfClub), which has had no updates since v1.0.21 (October 2026). It keeps QoC working on current Bondage Club releases (R134 and later). Changes are offered back to the original as pull requests. See [CHANGELOG.md](CHANGELOG.md) for what differs.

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

### Chat window resizer and text size

These moved to their own add-on, [Better Chat](https://github.com/TheSecretCoder123/BetterChat), in 1.3.0. Better Chat also puts whispers in a separate panel with a tab for each person. It picks up your QoC split and text size the first time it runs.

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
