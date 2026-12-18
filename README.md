# Kelvin's automation portfolio

Source for my public portfolio site, published with GitHub Pages at **https://kelvinncube.github.io/kelvin-automation-portfolio/**.

It shows automation projects through write-ups, diagrams, screenshots, recordings and redacted document samples. Workflow files themselves live in a private repo and never go here.

## How the site is built

It's a plain HTML and CSS site, with no build step. GitHub Pages serves the files on the `main` branch exactly as they are, so a merged change is live about a minute later.

| Path | What it is |
| --- | --- |
| `index.html` | The home page |
| `showcases/<name>/index.html` | One page per showcase |
| `assets/css/style.css` | The one stylesheet for every page |
| `assets/img/` | Screenshots, diagrams and other images |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is instead of running its Jekyll builder |

## Rules for this repo

- **This repo is public.** Anyone can read every file and its history, so nothing here may be importable or reusable: no workflow JSON, prompts or sheet templates.
- Use fictional client data only, and blur or redact anything that looks real in screenshots.
- No secrets, ever.
