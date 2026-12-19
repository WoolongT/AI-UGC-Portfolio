# Blake James · AI UGC Creative Portfolio

Self-contained GitHub Pages portfolio for Blake James, AI UGC Creative Director & Producer. One site now holds every published case study:

- **Case Study 02** — Multi-Model AI UGC Case Study (Ball AI Marcus 2×15s + Daily Hydration Naomi 2×15s). Featured first.
- **Case Study 01** — Mitten Extracts AI UGC Spec Campaign (4 cuts). Original v1 files and URLs are unchanged.

Both showcases are **Spec / Concept Portfolio Samples** created to demonstrate the AI UGC workflow. They are not official client endorsements or commissioned campaigns.

## Live URLs

After GitHub Pages publishes `main` from `/ (root)`:

- Site: `https://woolongt.github.io/AI-UGC-Portfolio/`
- Case Study 02 PDF: `https://woolongt.github.io/AI-UGC-Portfolio/Blake-James-AI-UGC-Case-Study-Portfolio.pdf`
- Case Study 01 PDF: `https://woolongt.github.io/AI-UGC-Portfolio/Blake-James-AI-UGC-Portfolio.pdf`
- Example v1 clip (unchanged): `https://woolongt.github.io/AI-UGC-Portfolio/assets/couch-unboxing-hook7.mp4`
- Example v2 clip: `https://woolongt.github.io/AI-UGC-Portfolio/assets/v2/setA-marcus-clip1-price-shock.mp4`

All site paths in `index.html` are relative (`./assets/...`, `./assets/v2/...`, `./Blake-James-AI-UGC-*.pdf`), so the portfolio works on the project GitHub Pages URL and on a custom domain.

## Structure

```
index.html                                         # Unified portfolio (relative asset paths)
assets/                                            # Case Study 01 fonts, posters, stills, strips, 4 MP4s
assets/v2/                                         # Case Study 02 posters, frames, ID cards, sheets, 4 MP4s
Blake-James-AI-UGC-Portfolio.pdf                   # Case Study 01 pitch deck (original v1 URL)
Blake-James-AI-UGC-Case-Study-Portfolio.pdf        # Case Study 02 pitch deck
.nojekyll                                          # Serve static files on GitHub Pages without Jekyll
README.md
```

Case Study 01 hashes from the original site (`#work`, `#gallery`, `#process`, `#packages`) still land on the matching sections.

## Merge convention for Case Study 03+

Keep this site additive. Do not overwrite earlier case studies or break URLs already shared with clients.

1. **Never move, rename, or delete published files.** Existing paths under `assets/`, the two root PDFs, `index.html`, and `.nojekyll` must keep resolving.
2. **Give each new case study its own asset namespace.** Put Case Study 03 media in `assets/v3/` (then `assets/v4/`, and so on). Do not drop new files into `assets/` or `assets/v2/` if the filename could collide.
3. **Give each new pitch deck a unique root filename**, for example `Blake-James-AI-UGC-Case-Study-03-Portfolio.pdf`, so it gets a clean GitHub Pages URL.
4. **Add a new section in `index.html`.** Keep prior section IDs (`#cs01`, `#cs02`, `#work`, `#gallery`, `#process`, `#packages`, `#decks`). Feature the active pitch first only by adding a new `#cs03` block and nav/tab link; leave older case-study markup and media paths in place.
5. **Use relative URLs only** (`./assets/v3/...`) so project Pages (`/AI-UGC-Portfolio/`) and custom domains both work.
6. **Keep `.nojekyll` in the repo root.**
7. **Document the new case study in this README** with its section ID, asset folder, PDF filename, and live URLs.
8. **Verify before merge:** serve the repo locally, confirm every previously published asset/PDF/clip still returns HTTP 200, and confirm the new clips play inline with poster frames.

## Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **`main`** and folder **`/ (root)`**, then save.

The Case Study 02 PDF is linked from the top-right **Case Study 02 PDF** button. The original Case Study 01 deck remains available at the same URL clients already have.
