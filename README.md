# Battle Rigs

A mobile hero shooter prototype: Titanfall 2's theme with Brawl Stars' controls and look. Pick an Operator, earn a Rig, and fight 3v3 or 4v4 against bots.

**Play:** open the GitHub Pages link for this repo on your phone, then add it to your home screen:

- **iPhone (Safari):** Share button → **Add to Home Screen**.
- **Android (Chrome):** menu (⋮) → **Add to Home screen** / **Install app**.

It opens full screen in landscape, like a normal app. After the first visit it also works offline.

## Modes

- **Team Deathmatch** (3v3, first to 15)
- **Hardpoint** (3v3)
- **Capture the Flag** (3v3)
- **Skirmish** (4v4 on Crossfire: grunts, home bases with turrets and a Core)
- **Training Ground**

## What's in the repo

| File | What it is |
|---|---|
| `index.html` | The whole game (three.js r128, loaded from cdnjs) |
| `manifest.webmanifest` | Home-screen app settings: name, icon, full screen, landscape |
| `sw.js` | Offline cache; always fetches the newest game when online |
| `icons/` | App icons |

## Updating

Replace `index.html` and push. GitHub Pages redeploys in about a minute; players get the new version the next time they open the app online.
