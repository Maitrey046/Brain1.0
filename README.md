# Inside the brain

An interactive educational brain atlas built as a static website. It uses Three.js for the 3D scene and plain HTML, CSS, and JavaScript for the interface. There is no build step, server code, or database.

## Run locally

Serve this folder over HTTP. From the project directory, run:

```sh
python3 -m http.server 4173
```

Then open <http://localhost:4173>. A local HTTP server is needed because browsers restrict JavaScript module imports from `file://` URLs. The 3D engine is loaded from the pinned Three.js CDN URL in `index.html`; an internet connection is needed for the 3D scene. If it cannot load, the region guide and process descriptions remain available and the page shows a fallback message.

## Publish with GitHub Pages

1. Create a GitHub repository and add the files in this folder to its root: `index.html`, `styles.css`, `app.js`, and `README.md`.
2. Push the files to the repository's `main` branch.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then save.
6. Wait for the Pages deployment to finish. The project site will appear at `https://<username>.github.io/<repository>/`.

All project-local references are relative (`./styles.css`, `./app.js`), so they resolve under the repository path as well as at the domain root. No root-relative asset paths or build configuration are needed. Three.js is pinned to version 0.170.0 on jsDelivr; Google Fonts are optional presentation assets. The core site remains usable if these external resources are unavailable.

## Interaction

- Drag or swipe the model to rotate it; scroll or pinch to zoom; use the **Reset view** control to restore the camera.
- Click a visible region label/model area or choose a region from the guide. The guide shows its location and a short function summary.
- Choose one of five process sequences, select a step, or play the sequence to see participating regions and a moving pathway.
- Toggle labels and return to the whole-brain view from the model controls or the bottom of the page.
- The canvas is keyboard-focusable: use arrow keys to rotate and `+`/`-` to zoom. Interface controls have visible keyboard focus.

## Educational scope

This is a schematic, anatomically inspired illustration, not a medical or diagnostic model. Structures, positions, functions, and pathways are simplified for general learning; real brain activity is distributed, overlapping, and more complex than the sequences shown here. It is not to scale.
