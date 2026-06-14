# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is **Awesome Home Assistant** — a curated "awesome list" of Home Assistant
resources (additional software, tutorials, custom integrations, add-ons, custom
dashboard cards & plugins, cookbooks, example setups, and more). It is published
both as a GitHub `README.md` and as a static documentation site at
**https://www.awesome-ha.com** (canonical repo: `frenck/awesome-home-assistant`).

The repository's single source of truth is **`README.md`**. The MkDocs site is
generated from it — no separate prose content is authored in `docs/`. The only
"code" here is light Python/MkDocs tooling plus a build shell script.

## Repository Structure

```
.
├── README.md                  # THE awesome list — source of truth for all content
├── mkdocs.yml                 # MkDocs (Material theme) site config
├── requirements.txt           # Pinned Python build deps (mkdocs + plugins)
├── scripts/
│   └── build.sh               # Builds the README into the website via mkdocs
├── docs/
│   └── css/extra.css          # Site styling (other docs/*.md are generated, gitignored)
├── images/                    # Logos/icons (svg + png sizes) copied into the site
└── .github/
    ├── workflows/awesome.yml  # CI: awesome-lint
    ├── CONTRIBUTING.md         # Contribution guidelines (link rules, entry format)
    ├── CODE_OF_CONDUCT.md
    ├── LICENSE.md              # Content is CC BY 4.0
    ├── CODEOWNERS, FUNDING.yml, dependabot.yml
    ├── ISSUE_TEMPLATE/         # new.yml, update.yml, remove.yml, z-other.yml, config.yml
    └── PULL_REQUEST_TEMPLATE.md
```

Note on generated files (see `.gitignore`): `docs/*.md` and `docs/images/` are
generated at build time and are **not** committed. `site/` (the built output) is
also ignored. Do not hand-edit those — edit `README.md` and the `.github/*.md`
source files instead.

## How README and the MkDocs Site Relate

`scripts/build.sh` wires the source files into `docs/` and then builds:

1. `pip install -r requirements.txt`
2. Copies `images/*` into `docs/images/`
3. Symlinks source markdown into `docs/`:
   - `README.md`            → `docs/index.md`  ("The Awesome List")
   - `.github/CONTRIBUTING.md` → `docs/contributing.md`
   - `.github/LICENSE.md`      → `docs/license.md`
   - `.github/CODE_OF_CONDUCT.md` → `docs/code-of-conduct.md`
4. Runs `mkdocs build`

So **all list content lives in `README.md`**; the site is just a rendered view.
The nav in `mkdocs.yml` only exposes `index.md` (The Awesome List) and
`contributing.md`.

## Building / Serving the Docs Site

Requires Python with the pinned deps from `requirements.txt`
(`mkdocs==1.6.1`, `mkdocs-material==9.6.23`,
`mkdocs-git-revision-date-localized-plugin==1.5.0`, `mdx_truly_sane_lists==1.3`).

```bash
# Install build dependencies
pip install -r requirements.txt

# Full build exactly as CI/site would (sets up docs/ symlinks + images, then builds)
./scripts/build.sh          # output goes to site/

# Live preview while editing (after build.sh has set up docs/index.md, etc.)
mkdocs serve                # http://127.0.0.1:8000

# Build only (assumes docs/ is already wired by build.sh)
mkdocs build
```

The `git-revision-date-localized` plugin reads git history, so build in a real
checkout (CI uses `fetch-depth: 0`).

## Adding / Editing Entries (Conventions)

These rules come from `.github/CONTRIBUTING.md` and the structure of `README.md`.
Follow them exactly — `awesome-lint` enforces several in CI.

**Entry format:**
```markdown
- [project-name](http://example.com/) - A short description ends with a period.
```
- Description must be short, descriptive, and **end with a period `.`**.
- **Do not mention "Home Assistant" in the description** — it is implied.
- Check spelling/grammar; remove trailing whitespace.

**Ordering — NOT alphabetical:** Links have no pre-established order. Add a new
entry as the **last item in its category** (order reflects contribution order).
This is stated both in the README intro and the contributing guide.

**Category placement:** Place the entry under the most appropriate existing
`##` / `###` section. Top-level sections in `README.md` include: How to use,
Installing, In case you need help (Official/Other Communities), Public
Configurations, Add-ons (Official / Third Party), Dashboards, Custom
Integrations, DIY, Online Resources, Uncategorized, Alternative Home Automation
Software, Other Awesome Lists.

**Adding a new section/category:** Give it a description ending in a period,
and add it to the `## Contents` table of contents near the top of `README.md`.

**Link eligibility:** Targets must be widely recommended, well known/discussed
in the community, related to Home Assistant (or usable with it), and written in
English. Self-promotion is discouraged.

**One PR per link.** Search existing entries first to avoid duplicates.

**Deleting a link** is appropriate when it no longer works with the latest Home
Assistant, is abandoned/deprecated, is a dead link, or (for software) is missing
a license.

## Scripts

- `scripts/build.sh` — the only script. Sets `errexit/nounset/pipefail`, wires
  `docs/` from source files, copies images, and runs `mkdocs build`. Use it for
  a faithful local/CI build.

## CI Checks

- **`.github/workflows/awesome.yml`** ("Awesome CI"): runs `npx awesome-lint`
  on every push, pull request, and on a daily schedule (`cron: 0 12 * * *`).
  This validates the awesome-list format (entry/heading structure, etc.), so
  keep `README.md` lint-clean.
- **Dependabot** (`.github/dependabot.yml`): daily updates for `pip` (the MkDocs
  deps in `requirements.txt`) and `github-actions`. Most recent commits in this
  repo are Dependabot dependency bumps.

Note: `README.md` starts with `<!--lint disable double-link-->`; preserve such
inline awesome-lint directives when editing.

## Licensing

List content is licensed **Creative Commons Attribution 4.0** (see
`.github/LICENSE.md`); original setup by Franck Nijhof. The list is not
affiliated with or endorsed by Home Assistant.
