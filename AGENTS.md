# AGENTS.md

Guide for AI agents working in this repository. The human overview is in [README.md](README.md).

## What this is

The GitHub profile repository for `newbe36524` (the repo with the same name as the user). Its README is the profile page. There is no application code, no build, no test and no lint.

## Layout

- `README.md`: the profile page, written by hand. It shows `assets/workspace-overview.png`. Its numbers (45 merged Dapr PRs, star counts, desktop release downloads, commit counts) come from the GitHub API and go stale; re-check them before changing the text.
- `LICENSE`: MIT.
- `assets/`: images for the README, all hand-placed. Only `workspace-overview.png` is left; the unused screenshots were removed (they stay in Git history).
- `.github/settings.yml`: settings for the GitHub Settings app. Only `description` is set; the rest is commented template. The app is installed and applies it to the repository description.
- `.gitea/workflows/sync-main-2way.yml`: two-way sync of `main` between the NAS and GitHub.

## Conventions and traps

- The daily stats-card and snake workflow and its generated images were removed. Do not bring them back without the owner's request. GitHub may still show an old `Update Profile Assets` run list.
- This repository's workflow form is `local-hub-source-2way`. Commits go to `main` on `origin` (the NAS); the hub relays to GitHub, and the bot also commits to GitHub's `main`. Run `git pull --rebase origin main` before pushing. Never force-push. Never push to the GitHub remote directly.
- `sync-main-2way.yml` needs the `GH_SYNC_TOKEN` secret. Do not write secret values into any file or commit message.
- The `description` in `.github/settings.yml` is the owner's chosen profile line (Summer 2027 internship search). Update it when the job search status changes, because the Settings app overwrites the live description.
- The README holds the owner's personal details (career, education, contact links). Only the owner updates those facts; do not invent or add contact details.
