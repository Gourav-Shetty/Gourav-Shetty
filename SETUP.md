# Setup - Gourav-Shetty/Gourav-Shetty

Everything here is ready to push. After that, the animations keep themselves up to date.

## 1. Push the files

Clone your profile repo (or use your existing clone) and copy everything from this
folder into it, keeping the structure:

```
Gourav-Shetty/
├── README.md
├── assets/
│   ├── hero.svg
│   └── divider.svg
├── optional/
│   └── metrics-section.md
└── .github/
    └── workflows/
        ├── snake.yml
        ├── pacman.yml
        └── metrics.yml     (optional, see step 4)
```

Then:

```bash
git add .
git commit -m "animated profile README"
git push
```

Once pushed, the README will render the animated hero, divider and typing line
immediately. The snake and pacman images stay blank until step 2 runs once.

## 2. Turn on the contribution animations

The two workflows in `.github/workflows/` generate the snake and pacman SVGs and
push them to their own branches (`output-snake`, `output-pacman`).

- They run on every push to `main` and daily at midnight UTC, so the first push
  should trigger them automatically.
- Or run them by hand: Actions tab → "generate snake" → Run workflow (same for
  "generate pacman").
- First run takes a few minutes. When the branches appear, refresh your profile.

Check: `https://github.com/Gourav-Shetty/Gourav-Shetty/tree/output-snake`

Note: GitHub disables scheduled workflows after ~60 days of repo inactivity.
If the animations freeze, open the Actions tab and click "Enable workflow".

## 3. Customize

| What | Where |
|---|---|
| Snake colors | `.github/workflows/snake.yml` - `color_snake`, `color_dots` |
| Terminal text in hero | `assets/hero.svg` - the `<text>` lines |
| Typing lines | the `lines=` list in the typing SVG URL in `README.md` |
| Stats theme | the `bg_color` / `title_color` params in `README.md` |
| Contact badges | the commented block at the bottom of `README.md` |

## 4. Optional: metrics

`lowlighter/metrics` makes the fanciest stats card (terminal template + 3D
commit calendar). It needs a personal access token:

1. GitHub → Settings → Developer settings → Personal access tokens →
   Fine-grained tokens → Generate new token
2. Repository access: only `Gourav-Shetty/Gourav-Shetty`; permission
   `Contents: Read and write`
3. In the profile repo: Settings → Secrets and variables → Actions →
   New repository secret → name it `METRICS_TOKEN`
4. Keep `.github/workflows/metrics.yml`, push, run the "generate metrics"
   workflow once
5. Paste `optional/metrics-section.md` into `README.md` where you want the card

If you don't want it, just delete `metrics.yml` and `optional/`.

## 5. Local preview

Open `assets/hero.svg` in a browser (animations only play in a browser, not in
an editor preview pane). The README itself can be previewed with any markdown
viewer, though GitHub-hosted images only load online.
