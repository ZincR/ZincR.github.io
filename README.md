# zincr.github.io — personal site source

Plain HTML/CSS with no build step. Edit `index.html` / `design.html` directly.

## Publish on GitHub Pages
1. On GitHub, create a **public** repo named exactly `ZincR.github.io`.
2. Upload or push everything in this `site/` folder to the repo root (`index.html` must be at the top level).
3. In the repo, open Settings, then Pages. Under Source choose *Deploy from a branch*, pick `main` and `(root)`, and save.
4. The site is live at `https://zincr.github.io` within a minute or two.

## Still to fill in (search for `TODO` in the HTML)
- PhysXR paper link once public
- Paper videos (embed from YouTube/Vimeo instead of committing large files)

## Layout
- `favicon.ico`, `apple-touch-icon.png`, `assets/favicon-*.png`: the ZincR logo, squared (source: `05_about/logo-square-1024.png`)
- `cv.pdf`: web copy of the two-page academic CV, compiled from `00_original-materials/Ning_Zhang_CV.tex` with the phone line removed
- `assets/img/research/` — wide teaser strips (Figure 1 of each paper)
- `assets/img/projects/` — 3:2 thumbnails for course projects
- `assets/img/design/` — 3:2 tiles for design.html
- `assets/pdf/` — course reports and slides linked from the Projects list
- `music-vae/`: the 6.7960 blog post (audio converted to MP3, fonts set to Helvetica)
- `assets/video/`: short muted loops shown on the page (`*-loop.mp4`, `*-poster.jpg`) and compressed full videos (`*-video.mp4`, all under 50 MB)
