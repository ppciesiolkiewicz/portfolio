# Portfolio

Piotr Ciesiolkiewicz's portfolio: every personal project on GitHub, plus work history.

One static page, no build step. `index.html` holds the content and styles; `assets/` holds images.

## Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## Add a project

Copy an `<li class="project">` block in the right section of `index.html`. Set `id`, `data-year` (the year it started) and, if it has a live site, `data-live`. The year strip at the top builds itself from those attributes.

## Deploy

Any static host works. On GitHub Pages: Settings → Pages → deploy from `main`, root folder. On Vercel: import the repo with no framework preset.
