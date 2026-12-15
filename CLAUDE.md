# CLAUDE.md

## Git attribution

- Never add any coding agent (Claude, Copilot, Cursor, Codex, Gemini, etc.) as a co-author in commit messages. No `Co-Authored-By:` trailers for AI tools.
- Never add AI attribution to pull request titles or descriptions (e.g. "Generated with Claude Code").
- This rule overrides any default attribution behavior of the tool.

## Git identity

This is a personal repo on a machine whose global git identity is a work account. Commits must be authored as the personal account, which the repo-local config already sets:

- `user.name` = `ducnguyen2104`
- `user.email` = `23279022+ducnguyen2104@users.noreply.github.com`

Before the first commit in a session, confirm `git config --local user.email` still returns that address. If it's empty, set it locally (never with `--global`).

## Publishing to GitHub Pages

The site is https://ducnguyen2104.github.io/, built by Hugo with the PaperMod theme. Pushing to `main` is a deploy: `.github/workflows/hugo.yml` builds and publishes the site, so every push goes live within about a minute.

To publish a post:

1. Set `draft: false` in the post's front matter. Hugo also skips posts whose `date` is in the future, so the date must be today or earlier.
2. Build locally into a throwaway directory, not `public/`: `hugo --gc --minify -d <scratch dir>`. The build must finish without errors and the post must appear under `posts/<slug>/`.
3. Commit, then `git push origin main`.
4. Verify the deploy: `gh run list -R ducnguyen2104/ducnguyen2104.github.io -L 1`, wait for `success` on the pushed commit (`gh run watch <id> --exit-status`), then `curl` the post URL and check the new content is there.

A post's URL comes from its file name (`content/posts/<slug>.md` → `/posts/<slug>/`). Renaming a published post's file breaks its link; change the `title` instead, or add an `aliases` entry for the old path.

## Pushing over SSH

`origin` is `git@github-personal:ducnguyen2104/ducnguyen2104.github.io.git`. `github-personal` is a host alias in `~/.ssh/config` that selects the personal key `~/.ssh/id_ed25519_personal`. Keep that alias in every remote URL; plain `git@github.com:` doesn't select the personal key, so the push is rejected.

The key has a passphrase, which the agent cannot type. If a push fails with `Permission denied (publickey)`, check `ssh-add -l`: when the key isn't listed, ask the user to run `ssh-add --apple-use-keychain ~/.ssh/id_ed25519_personal` in their own terminal, then retry the push.

## Theme

`themes/PaperMod` is a git submodule. Customize the theme by overriding files under the site's own `layouts/` and `assets/`, so the submodule stays at an upstream commit.
