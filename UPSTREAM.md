# Fork notes

Fork of [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) (AGPL-3.0; keep `LICENSE`, and if you run a modified build as a network service you must offer its source).

Remotes: `origin` = this fork, `upstream` = LewisOrton/tailremote.

## Pull upstream updates

Strategy: **rebase**, not merge. History stays linear, our patches stay a short stack on top of upstream, and each rebase conflict is small and local to one patch.

```sh
git fetch upstream
git switch main
git rebase upstream/main            # replays our few commits on top of upstream
git push --force-with-lease origin main

# then each feature branch, one at a time
git switch feat/<name>
git rebase main
git push --force-with-lease origin feat/<name>
```

Rules that keep it cheap:

- `main` = upstream + this doc only. Never put feature work on `main`.
- One topic per branch: `feat/<name>` or `fix/<name>`, branched from `main`, small commits.
- `git config rerere.enabled true` so a repeated conflict is resolved once.
- Check what changed before rebasing: `git log --oneline main..upstream/main` and `git diff main...upstream/main --stat`.
- Upstream closes external PRs automatically (see README "Philosophy"): do not open PRs there; file Issues instead.

## Gotcha: the built-in updater

`macos/Sources/TailRemote/Updater.swift` polls `https://updates.tailremote.com/latest.json` and would replace a custom build with the upstream release. A custom build must disable or repoint the updater before it is installed anywhere.
