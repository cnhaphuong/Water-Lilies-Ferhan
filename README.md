# Nymphaea

An interactive 3D animation of blue water lilies growing on a night pond. A drop of light falls into dark water, and its ripples wake three lily pads. Each pad, bud and flower is drawn as a network of glowing lines and yellow nodes, then fills with colour from the centre outward. Once the lilies bloom, mist drifts over the water, fireflies wander and moonlight glints on the surface.

## Try it

Open `index.html` in a browser, or visit the live page on GitHub Pages (see below).

- **Drag** to look around, and **pinch or scroll** to zoom.
- **Tap the water** to send out ripples.
- **Tap a pad, flower or bud** to make it tremble and release light dust. Tap quickly several times for a stronger movement.
- **Press and hold a bud** to make it open. Let go and it closes again.
- **Sound off / on** switches on a soft ambient soundscape, with a note for each flower and bud.
- **Grow again** replays the animation from the start.

## Publish it with GitHub Pages

1. Create a new repository on GitHub and upload `index.html` (and this README).
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute or two, the page appears at `https://<your-username>.github.io/<repository-name>/`.

## Notes

- This is one self-contained HTML file. It loads [three.js](https://threejs.org) r128 and two Google Fonts from public CDNs, so it needs an internet connection.
- The graphics are generated entirely in code: the pads, petals, textures, mist, water and sound use no image or audio files.
- It runs on phones and desktops. On older devices, the opening bloom may not run smoothly.
