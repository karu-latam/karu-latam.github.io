# Karu landing page

The public landing page for Karu (predictive markets technology): one static page, `index.html`
with `styles.css` and `script.js`. No build step, no dependencies. Served by GitHub Pages at
karu-latam.github.io from the root of `main`.

Several developers work here. How work is done (issue → branch → PR, no production credentials in
the cloud) is in `.claude/rules/team-workflow.md`, which loads automatically. Base branch: `main`.

## Commands

| For | Run |
|---|---|
| Check before every PR | Open `index.html` in a browser (or `npx serve .`): the page loads with no console errors, and links and anchors work. Check a narrow (phone) width too. |

## Deploy

GitHub Pages publishes `main` on every merge. Confirm with
`gh api repos/karu-latam/karu.github.io/pages/builds/latest --jq .status`.

## Guardrails

- Plain HTML, CSS and JavaScript: no framework, bundler or build step.
- No trackers or new third-party scripts without a developer's OK.

## Language

Page copy is English. Commits, issues and PRs are in English.
