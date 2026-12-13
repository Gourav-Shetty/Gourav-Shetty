# Setup - Gourav-Shetty/Gourav-Shetty

The README is pushed and working. This file covers the moving parts.

## What's in here

```
Gourav-Shetty/
├── README.md              mario banner + pacman graph + stack + featured work
├── optional/
│   └── metrics-section.md optional metrics card snippet
└── .github/
    └── workflows/
        ├── pacman.yml     regenerates the pacman graph daily
        └── metrics.yml    optional, manual-only until you add a token
```

## Pacman contribution graph

`pacman.yml` regenerates the animation daily and pushes it to the
`output-pacman` branch. It runs on every push to `main` too, and can be
triggered by hand: Actions tab → "generate pacman" → Run workflow.

Note: GitHub disables scheduled workflows after ~60 days of repo inactivity.
If the animation freezes, open the Actions tab and click "Enable workflow".

## Optional: metrics

`lowlighter/metrics` makes the fanciest stats card (terminal template + 3D
commit calendar). It needs a personal access token:

1. GitHub → Settings → Developer settings → Personal access tokens →
   Fine-grained tokens → Generate new token
2. Repository access: only `Gourav-Shetty/Gourav-Shetty`; permission
   `Contents: Read and write`
3. In the profile repo: Settings → Secrets and variables → Actions →
   New repository secret → name it `METRICS_TOKEN`
4. Run the "generate metrics" workflow once (Actions tab)
5. Paste `optional/metrics-section.md` into `README.md` where you want the card
6. Optional: uncomment the schedule in `metrics.yml` so it refreshes itself

If you don't want it, delete `metrics.yml` and `optional/`.

## Customize

| What | Where |
|---|---|
| Banner | the mario `<img>` at the top of `README.md` |
| Pacman colors | `.github/workflows/pacman.yml` (theme options in the action docs) |
| Stats theme | the `bg_color` / `title_color` params in `README.md` |
| Contact badges | the `## contact` section in `README.md` |
