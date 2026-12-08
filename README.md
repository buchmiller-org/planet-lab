# Planet Lab

Playable browser prototypes and private design documentation for independent planet-terraforming game concepts.

Live site: https://buchmiller-org.github.io/planet-lab/

Only the contents of `site/` are published to GitHub Pages (via `.github/workflows/deploy.yml`). All design docs, concept art, handoff notes, and archives stay in the repository without being deployed.

---

## Repository Layout

```text
.
├── .github/workflows/deploy.yml   # Publishes ONLY site/ to GitHub Pages
├── AGENTS.md                      # Multi-concept isolation & agent workflow rules
├── site/                          # PUBLIC — deployed to GitHub Pages
│   ├── index.html                 # Hub landing page (relative links, repo-name agnostic)
│   ├── favicon.svg
│   └── prototypes/
│       └── hexaform/              # Playable HEXAFORM single-file HTML builds (v1–v4)
├── docs/                          # PRIVATE (repo-only) — isolated per concept
│   ├── hexaform/                  # Active GDD, content sheet, branding, art & SESSION_HANDOFF.md
│   ├── overseer-terraformer/      # Future concept note
│   └── pocket-planet-crafter/     # Future concept note
└── archive/                       # PRIVATE (repo-only) — legacy Terrafold docs & art
```

---

## Local Preview

All prototypes are self-contained single-file HTML apps using relative links:

* Open `site/index.html` directly in any modern browser, **or**
* Serve `site/` locally (for example: `python -m http.server 8000 --directory site`).

---

## GitHub Pages Deployment

1. In GitHub: **Settings → Pages → Build and deployment → Source** → select **GitHub Actions**.
2. Pushing to `main` (or triggering **Actions → Deploy to GitHub Pages → Run workflow**) builds `dist/` exclusively from `site/`, validates relative links in `index.html`, and publishes the site at `https://buchmiller-org.github.io/planet-lab/`.

---

## Adding a Prototype or Concept

1. Put design docs and session handoffs in `docs/<concept-slug>/`.
2. Put playable builds in `site/prototypes/<concept-slug>/v1.html` (etc.).
3. Add a card/section to `site/index.html` using relative `./prototypes/<concept-slug>/...` links.
4. Register the new concept in `AGENTS.md` to preserve strict concept isolation.
