# 0-app-template

The starting point for a new [forkable-co](https://github.com/forkable-co) **0-suite** app. Click
**“Use this template”**, and your repo is born compliant with the shared standards and CI.

## What you get out of the box

- **`AGENTS.md`** (+ **`CLAUDE.md`** symlink) — the [0-contrib](https://github.com/forkable-co/0-contrib)
  standards, generated. AI tools auto-ingest it; **don't hand-edit it** (CI will fail).
- **`.agents-this-repo.md`** — your app's own `## This repository` section, appended on render.
- **`.0-contrib-ref`** — the 0-contrib commit you render against (pinned).
- **`.github/workflows/agents.yml`** — the drift gate: re-renders against the pin and fails the PR on drift.
- **`.github/workflows/bump-agents.yml`** — weekly PR when the standards advance.

## First steps after creating from this template

```sh
# clone 0-contrib alongside your new repo
git clone https://github.com/forkable-co/0-contrib ../0-contrib

# 1. edit .agents-this-repo.md — rename the heading, fill in stack + commands
# 2. re-render and pin
../0-contrib/scripts/render-agents.sh > AGENTS.md
git -C ../0-contrib rev-parse HEAD > .0-contrib-ref
ln -sf AGENTS.md CLAUDE.md

git add -A && git commit -m "chore: initialise 0-suite standards"
```

Then build your app. Pull shared plumbing from [0-libs](https://github.com/forkable-co/0-libs)
(`zero-tenant`, `zero-auth`, …) rather than reinventing auth/tenancy — see the standards’ *Shared code* rule.

**A web SPA wires i18n from the start.** All user-facing strings go through the shared i18n runtime
(`@0/i18n` + `src/i18n` + catalogs embedded from [0-i18n](https://github.com/forkable-co/0-i18n)), and the
app ships the **`i18n-lint`** gate in `typecheck`/CI so a bare string literal fails the build (standards’
*Time & i18n* rules). Copy an existing app (e.g. `file0`'s `web/scripts/{i18n-build,i18n-lint}.mjs` +
`src/i18n/`) as the reference — it's baseline, not a later retrofit.

MPL-2.0.
