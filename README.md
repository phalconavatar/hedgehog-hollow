# Hedgehog Hollow 🦔

A kid-friendly mine-finding puzzle game. Dig up the garden without waking the sleepy hedgehogs!

Everything is in one file, `index.html`, with no downloads or internet needed.

## Play locally

Double-click `index.html` to open it in any browser.

## Put it on GitHub Pages

1. Create a new repository on GitHub, for example `hedgehog-hollow`.
2. Upload `index.html` (and this README) to the repository, using **Add file → Upload files** or git:

   ```powershell
   git init
   git add index.html README.md
   git commit -m "Hedgehog Hollow game"
   git branch -M main
   git remote add origin https://github.com/YOUR-NAME/hedgehog-hollow.git
   git push -u origin main
   ```

3. On GitHub, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
4. After a minute the game will be live at `https://YOUR-NAME.github.io/hedgehog-hollow/`.

## Features for kids

- Four board sizes, from **Tiny** (6×6, 4 hedgehogs) to **Big** (12×14, 28 hedgehogs)
- The first dig is always safe and opens up an area
- No harsh "game over": waking a hedgehog shows it, and you can keep playing (fewer stars at the end)
- 💡 Three hints per game that dig a safe square
- 🎲 Dots mode replaces numbers with dice-style dots for kids who are still learning numbers
- 🌻 Planting mode for tablets, plus press-and-hold or right-click to plant a flower
- Cheerful sounds (can be muted), confetti, and star ratings
- Best times saved per board size (perfect games only)
- Keyboard play: arrow keys, Enter/Space to dig, F to plant a flower
