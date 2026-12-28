# Horseman Cowl Designer

An interactive page for designing a double-knitted band in the spirit of M.C. Escher's *Horseman* (1946): draw a motif with glide symmetry, choose how the band loops, twists and folds, and download the charts, the written pattern and a paper model.

**Open the designer:** https://epimono.github.io/horseman-cowl-designer/

By Shiying Dong.

## What it does

- **Motif:** paint one strip of the repeat; the glide rule (mirror, slide half a repeat, swap colors) fills in the rest. Undo and redo, a shape suggester, and stitch-by-stitch edits in the middle region.
- **Band:** set the motif size, how many repeats go around each loop and across the middle, the twist (left-handed, right-handed or none), and the open or locked fold. See the band flat, as a middle region, and in 3D.
- **Pattern:** charts A, B and C with color-swapped versions, step-by-step instructions, yarn estimate and graft pairs. Download it as PDF, Word or LaTeX.
- **Paper model:** a cut-and-fold model of the band, as PDF, SVG or LaTeX.
- **Knitting mode:** a round-by-round tracker that remembers your place.
- **Your designs:** save designs in your browser, or copy a design code to share or back it up.

Everything runs in your browser. Designs and progress are stored in that browser only; nothing is sent anywhere.

## Running it yourself

The designer is a single page: `index.html`, plus `three.min.js` for the 3D view.

- **Online:** use the GitHub Pages link above.
- **Offline:** download the repository (Code → Download ZIP), unzip it, and open `index.html` in a browser. Everything works offline; headings fall back to a system font without an internet connection.

To host your own copy, fork the repository and turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` → `/ (root)`).

## Credits and license

© 2026 Shiying Dong. The designer is licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/): you may share and adapt it with credit, but not for commercial use. Patterns and charts you make with it are yours.

[![CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

The 3D view uses [three.js](https://threejs.org/) r128, © 2010–2021 three.js authors, MIT license (`three.min.js`, unchanged).

*Horseman* is by M.C. Escher, © The M.C. Escher Company B.V. The print is not included here; you can see it in the [Back in Holland gallery](https://mcescher.com/gallery/back-in-holland/) on the official Escher website (LW 342).
