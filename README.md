# Pratyush — Portfolio

An interactive, single-file portfolio page with a live particle background. The particles drift and connect to nearby neighbors, follow your cursor, and burst into color when you click or drag. Includes a confetti button, a "Pops" counter, switchable particle color modes, and a dark/light theme toggle. Built with plain HTML, CSS, and JavaScript — no build step, no dependencies to install.

## Files

| File | What it is |
|------|------------|
| `index.html` | The combined portfolio (start here) |
| `portfolio.html` | Portfolio-only version (calm connected particles) |
| `interactive.html` | Standalone particle playground (click/drag bursts, color modes) |
| `dummy.html` | Simple interactive demo (counter, confetti, theme toggle) |

## Run it

No setup needed. Open the file in any browser:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/index.html
```

The only external resource is Google Fonts (Space Grotesk + Inter). Everything else is self-contained.

## What's interactive (index.html)

- **Background particles** — drift, connect with lines, and follow your cursor.
- **Click / drag anywhere** — bursts colored particles and bumps the "Pops" counter.
- **Color modes** — Rainbow / Fire / Ocean change the burst colors (under the hero).
- **Celebrate button** — fires confetti and a toast.
- **Project cards** — hover to lift, click for a per-project toast.
- **Theme toggle** (🌙 in the nav) — flips the whole site between dark and light.

## Customize it

Open `index.html` in any text editor — everything you'll want to change is plain text:

- **Name & tagline** — in the `<header class="hero">` section.
- **About** — the paragraph inside `<section id="about">`.
- **Skills** — the `<span class="chip">` items inside `#skills`.
- **Projects** — the `<div class="card">` blocks inside `#work` (title, description, stack, and the `data-msg` toast text).
- **Contact links** — update the `mailto:` email and the GitHub / LinkedIn `href="#"` placeholders in `#contact`.
- **Colors** — edit the CSS variables in `:root` (and `body.light`) at the top of the `<style>` block.
- **Particle density** — change the `N` value in the script (lower = fewer particles).

## Notes

- Responsive down to mobile.
- Respects `prefers-reduced-motion` — animations dial back for users who request it.
- The particle field renders on a `<canvas>` behind the content.

## Deploy

It's a static file, so host it anywhere — Vercel, Netlify, GitHub Pages, or any static host. Just upload `index.html`.

---

Built with particles ✦
