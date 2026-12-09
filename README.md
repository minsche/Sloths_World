# 🦥 Sloth's World

A browser-based **2.5D side-scrolling** sloth game. The active direction is a bright tropical greenhouse, with a pre-rendered sloth character, bouncing trampolines, platforms and collectible mangoes.

## Play

- **A / D** or **← / →** to walk left or right.
- **Space / W / ↑** to jump.
- On touch devices, use the on-screen movement and jump buttons.
- Landing on a trampoline makes the sloth bounce automatically.
- Collect all the mangoes. Use the **↻** button to restart.

## Versions

- `index.html` routes to **`greenhouse-v2.html`**, now the active/default experience.
- `greenhouse-v2.html` is the current 2.5D greenhouse redesign.
- `greenhouse-sprites.html` and `greenhouse.html` are earlier 2.5D prototypes kept for reference.

The **original 3D room is no longer the homepage or an active game version**. It is still recoverable from Git history if needed.

## Hosting

No build step is required. The game uses Three.js from a CDN and can deploy on Netlify or GitHub Pages as a static site. Set the publish directory to the repository root.

The visual design and character animations remain work in progress.
