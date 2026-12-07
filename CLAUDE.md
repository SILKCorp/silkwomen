# CLAUDE.md: silkwomen

_Last verified: 2026-12-06._

The Silk Women: the public website of The SILK Women cooperative, a static HTML/CSS/JS site served at silkwomen.org.
Owner: unit reserve (Commander cmd-reserve). The repo names no other owner.

## Branches: one repo, three roles
- `master` (default): README.md and LICENSE only. No site and no CI. Site changes do not go here.
- `demo`: the site source, deployed to GitLab Pages (internal). Its `.gitlab-ci.yml` includes the FocusApiary `ci-templates` static-site pipeline.
- `gh-pages`: the public site, served by GitHub Pages from the root (`CNAME` = silkwomen.org). Its `.gitlab-ci.yml` runs `check:local-refs` on merge requests and on pushes to gh-pages.

Change the branch that serves the page. A change on one branch does not reach another.

## Build, test, run, ship
- Build: none. The site is plain files. Gruntfile.js and package.json come from an old template, and the gh-pages CI does not run them. There is nothing to build locally.
- Run: open the `.html` file in a browser. No server.
- Test: `bash scripts/check-new-missing-refs.sh <base-sha>` on gh-pages. This is what CI runs. It fails when a page or stylesheet points at a local file that does not exist.
- Ship: a Draft MR into the serving branch, pipeline green, then `hyperharness ship --no-wait`. `master` has no CI, so an MR into master has no pipeline to wait on. Say so on the MR.
- Deploy: a push to gh-pages publishes to GitHub Pages. The demo branch publishes to GitLab Pages. There is no Argo CD application, no namespace, and no Dockerfile.

## Traps
- `CNAME` sets the custom domain. Do not delete or edit it.
- The `CLAUDE.md` on `demo` and `gh-pages` is a copy of another organisation's site template (a business-registry lookup and direct pushes to gh-pages with no MRs). It does not describe this site. This repo ships by MR.
- The site is public and belongs to a real cooperative. No secrets, member data or internal hostnames in any branch.

## Decisions
- No ADRs exist on any branch (no docs/adr). None bind this repo.

## Fleet
- Fleet standards: `~/.claude/CLAUDE.md`. Ownership statement: hypervoid/hyperharness `src/hyperharness/prompts/ownership.md`. Read them there; do not copy them here.
