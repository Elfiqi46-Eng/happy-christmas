# ASCII Christmas Tree

A single-file animated scene: starfield, a tree that grows in from the bottom made of glyphs, baubles, fairy lights, a star, gifts and a "MERRY CHRISTMAS 2026" banner. Plain HTML, CSS and JavaScript on a canvas. No build step, no npm, no external files.

## Run locally
Double-click `index.html`, or open it in any modern browser.

Controls: Space or tap = pause, R = restart. Add `?t=12` to the URL to freeze the scene at 12 seconds.

## Publish on GitHub Pages
1. Create a new repository on GitHub (for example `christmas-tree`), public.
2. Add `index.html` (and this README) to the root of the repo, then commit to the `main` branch.
   - On the web: Add file > Upload files > drag both files > Commit changes.
3. Open Settings > Pages.
4. Under "Build and deployment", set Source to "Deploy from a branch", Branch to `main`, folder `/ (root)`, then Save.
5. Wait a minute or two. The site will be at `https://<your-username>.github.io/<repo-name>/`.

## Customise
Everything you will want to change is at the top of the script in `index.html`: `MESSAGE`, `CREDIT`, `GLYPHS`, the timing constants (`T_GROW`, `T_STAR`, `T_MSG` and so on), `ROT_SPEED`, and the colours.
