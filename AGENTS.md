# AGENTS.md

Guide for AI agents working in this repository. The human overview is in [README.md](README.md).

## What this is

The GitHub profile repository for `newbe36524` (the repo with the same name as the user). Its README is the profile page. There is no application code, no build, no test and no lint.

## Layout

- `README.md`: the profile page, written by hand. Only the stats and snake images below are generated.
- `LICENSE`: MIT.
- `assets/`: images for the README. `github-stats.svg`, `github-stats-dark.svg`, `github-snake.svg`, `github-snake-dark.svg` and `ocean.gif` are written by the workflow. The other files (`gamified-feedback.png`, `open-spec-proposal-workflow.png`, `workspace-overview.png`, `github-contribution-grid-snake.*`) are not written by the workflow.
- `.github/workflows/Generate Snake.yml` (workflow name "Update Profile Assets"): runs daily at 00:00 UTC and on manual dispatch. It regenerates the stats cards (GitHub Readme Stats Action) and the snake (`Platane/snk`) under `assets/`, then commits them to the default branch as `github-actions[bot]`.
- `.github/settings.yml`: settings for the GitHub Settings app (description, and similar). It is a template; see the traps below.
- `.gitea/workflows/sync-main-2way.yml`: two-way sync of `main` between the NAS and GitHub.

## Conventions and traps

- Do not hand-edit the generated files in `assets/` listed above. The daily workflow overwrites them. To change the stats or snake, change the workflow options.
- The README links the snake through `raw.githubusercontent.com/newbe36524/newbe36524/main/assets/...`, so those file names must stay the same.
- This repository's workflow form is `local-hub-source-2way`. Commits go to `main` on `origin` (the NAS); the hub relays to GitHub, and the bot also commits to GitHub's `main`. Run `git pull --rebase origin main` before pushing. Never force-push. Never push to the GitHub remote directly.
- `sync-main-2way.yml` needs the `GH_SYNC_TOKEN` secret. Do not write secret values into any file or commit message.
- `.github/settings.yml` still has the template description `description of repo~~~~~~~`. If the GitHub Settings app is installed for this repository, it would apply that text. Do not change it without the user's instruction.
- The README holds the owner's personal details (career, education, contact links). Only the owner updates those facts; do not invent or add contact details.
