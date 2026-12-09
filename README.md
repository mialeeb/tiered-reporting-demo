# Practical Implementation of Tiered Reporting (demo)

A clickable design prototype of a multi-tier report drafting flow: one report shown at three fictional classification tiers (Class Z, Y and X), with AI tier generation, generation reasoning, a document map, cross-tier Sync and AI Check. All names, places and report content are fictional.

## Files

- `index.html` is the whole prototype. It is one self-contained file: scripts, styles and fonts are inside it, and it makes no requests to other sites.

## Publish with GitHub Pages

1. Create a new **public** repository on GitHub (for example `tiered-reporting-demo`).
2. In the repository, choose **Add file > Upload files**, add `index.html` (and this README), and commit.
3. Open **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and save.
4. Wait for the first build (GitHub says changes can take up to 10 minutes). The site address is shown on the same Settings > Pages screen and has the form `https://<username>.github.io/<repository>/`.

To update the demo later, upload a new `index.html` over the old one.

## Notes

- Built for a desktop screen (designed at 1920 px wide and scaled to fit the window). It has not been tested on phones or touch screens.
- The page asks for the shared demo password once per browser tab. The check runs in the browser, so treat it as a courtesy barrier, not as security.
- Presenter controls: the **DEMO** button (bottom left) or Alt+Shift+P.
- Exported on 9 December 2026 from the published Claude artifact, version `1796837095-0637`. The React source in `LAS-React/original-flow` does not include the edits made on 8 and 9 December 2026.
- Edited in this repository on 9 December 2026, not in the Claude artifact or the React source: the "Good to know" labels are removed from the next-step hints (the paragraph gap stays); the feature guide's section labels use the guide's green with more space above them; hint text no longer leaves single words or tier letters alone on a line; and the Recipients list in the set-up form closes on any click outside it, including on the guide card (with the list open, a click on the dark backdrop closes only the list, not the form); guide text is 0.5 px larger (card body 14 px on a 1920 px window) and no guide text renders below 12 px at any window size; the restart button in the top bar now reads "Restart" beside its icon.
