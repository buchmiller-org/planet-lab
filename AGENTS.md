# Agent Instructions

This repository is a **multi-concept prototype hub** hosting independent web game prototypes (public under `site/`) alongside private design documentation and agent handoffs (under `docs/` and `archive/`).

---

## 1. Strict Concept Isolation (READ FIRST)

Each `<concept-slug>` is a **completely independent game** with its own mechanics, art direction, and design history:

| Concept Slug | Private Docs (NOT deployed) | Public Prototypes (deployed) |
| :--- | :--- | :--- |
| `hexaform` | `docs/hexaform/` | `site/prototypes/hexaform/` |
| `overseer-terraformer` | `docs/overseer-terraformer/` | `site/prototypes/overseer-terraformer/` *(not yet prototyped)* |
| `pocket-planet-crafter` | `docs/pocket-planet-crafter/` | `site/prototypes/pocket-planet-crafter/` *(not yet prototyped)* |

### Non-Negotiable Isolation Rules
1. **Confirm the active concept before exploring:** Work strictly within the concept named by the user. If the user's request does not clearly specify which concept is active, **ask before reading** any files inside `docs/<slug>/` or `site/prototypes/<slug>/`.
2. **Never read or search sibling concepts:** Do **not** open, grep, summarize, or draw inspiration from any other `docs/<other-slug>/` or `site/prototypes/<other-slug>/` folder unless the user explicitly asks to compare or port something across concepts.
3. **Do not follow cross-concept links:** Early brainstorm docs (e.g., comparison bullets in `concept.md`) may mention another concept for historical contrast—do **not** follow those links or pull in mechanics from the referenced concept.
4. **Ignore `archive/` by default:** `archive/` holds abandoned legacy designs (*Terrafold*). Only read it if the user explicitly asks.
5. **Keep shared hub edits minimal:** Only touch `site/index.html` when adding, renaming, or updating prototype links for the active concept. Never modify another concept's section.

---

## 2. Public vs. Private Publish Boundary

GitHub Pages is deployed via `.github/workflows/deploy.yml` using an **explicit allowlist**:

* **Deployed (Public):** **ONLY `site/`** is copied into `dist/` and published to GitHub Pages. Any `*.md` files inside `site/` are stripped automatically by CI.
* **Never Deployed (Repo-Only):** `docs/`, `archive/`, `AGENTS.md`, `README.md`, and `.github/`.

### Web Rules for `site/`
* **Use relative URLs only** (`./prototypes/...`, `./favicon.svg`) in `site/index.html` and prototypes. Never hardcode a GitHub repo name or root-relative `/repo-name/` path so the repo can be renamed freely without breaking Pages.
* **Self-contained prototypes:** Keep prototypes as standalone single-file HTML builds (or self-contained subfolders inside `site/prototypes/<slug>/`) unless a concept explicitly graduates to a build tool.
* **Never place GDDs, handoffs, or agent instructions inside `site/`.**

---

## 3. Starting / Resuming a Concept Session

* **Resuming an existing concept (e.g., `hexaform`):** Read `docs/<slug>/SESSION_HANDOFF.md` first (if present), plus the GDD/content docs inside `docs/<slug>/`.
* **Starting a new prototype for an existing concept:**
  1. Read only `docs/<slug>/concept.md` (and any docs inside `docs/<slug>/`).
  2. Create prototypes under `site/prototypes/<slug>/v1.html`, `v2.html`, etc.
  3. Add a new `<section class="concept">` block to `site/index.html` using relative `./prototypes/<slug>/...` links.
  4. Keep session notes in `docs/<slug>/SESSION_HANDOFF.md`.
* **Adding a brand-new concept:** Add matching `docs/<new-slug>/` and `site/prototypes/<new-slug>/` folders, add a row to the table above, and publish its prototypes in `site/index.html` once playable.
