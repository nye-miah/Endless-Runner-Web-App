# Endless Runner

A 2D sidescrolling endless runner game built with vanilla HTML5 Canvas. No dependencies, no build step — just open `index.html`.

## Play

Open `index.html` in any browser, or visit the GitHub Pages URL if deployed.

- **Jump**: Tap the screen or press `Space`
- Dodge obstacles and survive as long as possible
- Speed increases over time

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your game will be live at `https://<your-username>.github.io/<repo-name>/`

## Install as a PWA (Add to iPhone Home Screen)

1. Open the GitHub Pages URL in Safari on your iPhone
2. Tap the **Share** button
3. Tap **Add to Home Screen**
4. The game will install like a native app (landscape mode recommended)

> Note: you'll need to add `icon-192.png` and `icon-512.png` to the repo for the PWA icons to work. Any square images will do.

## Files

```
index.html      ← the entire game
manifest.json   ← PWA config (lets you install on iPhone)
README.md
```

## Customisation ideas

- Add a double jump (allow `player.vy = -13` once more while airborne)
- Add flying obstacles at different heights
- Add a coin/collectible system
- Swap canvas drawing for sprite images
- Add sound effects with the Web Audio API
