# AGENTS.md

This is a **bootstrap repo**: the shared baseline of repo-level config (`.gitignore`, `.editorconfig`, `.pre-commit-config.yaml`, and similar) applied when creating a new repository or bringing an existing one up to date.

## Templates

- The root `.editorconfig`, `.gitignore`, and `.pre-commit-config.yaml` are templates for *other* repos. Write them generic, so they fit any project that adopts them.
- Repos that already adopted a template will pull later changes, so make changes additive and backwards-compatible.
- `.gitignore` ends with an empty `# Project Files` section: the slot each adopting repo fills with its own entries. Keep it last.

## Checks

The files in this repo are validated with [pre-commit](https://pre-commit.com):

```sh
pre-commit install          # once per clone
pre-commit run --all-files  # run every hook
```

## `bootstrap-repo` skill

[`.claude/skills/bootstrap-repo/`](.claude/skills/bootstrap-repo/SKILL.md) applies the templates to a target repo.

- It reads the templates from its own `templates/` folder, which holds symlinks to the root files. The root files are the source of truth, and adopting repos pull from there. Edit the root files, never the links.
- The skill folder must stay self-contained so that it can be zipped and uploaded to claude.ai: no paths outside its own folder except through the `templates/` links. Keep the frontmatter to keys claude.ai accepts (`name`, `description`, `license`, `allowed-tools`, `metadata`, `compatibility`).
- To use it locally from any repo, symlink it: `ln -s "$PWD/.claude/skills/bootstrap-repo" ~/.claude/skills/bootstrap-repo`.
- To use it in the cloud (claude.ai and Claude Code on the web), upload the zip from the latest GitHub release in claude.ai under Settings → Capabilities → Skills. `.github/workflows/release-skill.yml` builds that zip and checks it on every merge to `main` that touches the skill or templates. If you change which templates are bundled or which frontmatter keys claude.ai accepts, update the workflow's checks to match.
- New stack support goes in `HOOKS.md` as a signal plus a hook block; hooks every repo needs go in the root `.pre-commit-config.yaml` instead.
