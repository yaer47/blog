# AGENTS.md

## Cursor Cloud specific instructions

This repository is `digoal/blog` — a large **static Markdown archive** of PostgreSQL/Greenplum
technical articles (organized as `YYYYMM/YYYYMMDD_NN.md`, plus topic indexes under `class/`
and a legacy archive under `old_blogs_from_163/`). There is **no application code, package
manager, build system, or automated test/lint suite**. The only executable code is a set of
Bash maintenance scripts.

### Regenerating the indexes ("build")
- Run from the **repository root**: `bash generate_readme.sh`
- It rewrites the root `README.md` and every per-month `readme.md` from article contents, and
  appends standard footer links (flag counter, blog-entry link, Aliyun promo) to any article
  that does not already have them. It also recurses into `old_blogs_from_163/`.
- It is effectively **idempotent** on an already-generated tree: re-running it produces **no
  git diff** (footers are skipped when already present). Takes ~10s.
- The script `cd`s into each date directory, so it must be invoked from the repo root.
- Related helper scripts live in `class/` (`ins_tag.sh`, `del_tag.sh`, `1_fix_path.sh`,
  `get_class.sh`) for maintaining the topic classification indexes.

### Running / previewing the content (the "application")
- The content is meant to be read as GitHub-rendered Markdown. To preview locally with
  GitHub-faithful rendering, use `grip` (installed by the update script into `~/.local/bin`,
  which is not on `PATH` by default):
  `~/.local/bin/grip . 0.0.0.0:6419` then open `http://localhost:6419/`.
- Navigate to any article by appending its path, e.g. `http://localhost:6419/201801/20180121_01.md`.
- `grip` renders Markdown via the GitHub API, so it needs network access. Unauthenticated
  requests are rate-limited (~60/hour); pass a token via `grip --user <u> --pass <token>` or
  `GRIP_ACCESS_TOKEN` if you hit rate limits.

### Notes
- There are no lint or test commands for this repo.
- Line-ending issues in individual articles can be fixed with `dos2unix` (see the header
  comment in `generate_readme.sh`); `dos2unix` is not installed by default.
