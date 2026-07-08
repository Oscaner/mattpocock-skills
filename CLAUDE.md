# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **Claude Code plugin marketplace wrapper** around [mattpocock/skills](https://github.com/mattpocock/skills). This repo owns no skills of its own — it re-publishes the upstream repo (vendored as a git submodule at `mattpocock-skills/`) via a marketplace manifest so users can install it with `/plugin marketplace add …`.

The wrapper exists because the upstream ships a `plugin.json` but no `marketplace.json`; this repo supplies only the outer marketplace layer.

## Architecture

Two-layer plugin layout:

- [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json) — the marketplace manifest owned by this repo. Its single `plugins[]` entry has `source: "./mattpocock-skills"`, pointing at the submodule.
- [mattpocock-skills/](mattpocock-skills/) — git submodule pinned to a commit of `mattpocock/skills`. Contains the actual `.claude-plugin/plugin.json` and all skills under `skills/{engineering,productivity,…}/`. **Do not edit files inside the submodule** — upstream changes belong upstream; here we only bump the submodule pointer.

Install flow for consumers:

```
/plugin marketplace add <this-repo>
/plugin install mattpocock-skills@mattpocock-skills
```

The first `mattpocock-skills` is the plugin name; the second is the marketplace name — both defined in `marketplace.json`.

## Common tasks

**Update to a newer upstream release** — bump the submodule, then re-sync the version fields in `.claude-plugin/marketplace.json` to match `mattpocock-skills/package.json`:

```bash
git submodule update --remote mattpocock-skills
# then edit marketplace.json: metadata.version and plugins[0].version
```

Both `metadata.version` and the plugin's `version` should mirror the upstream `package.json` `version`, since this wrapper has no independent versioning.

**Inspect what's published** — the authoritative skill list lives in [mattpocock-skills/.claude-plugin/plugin.json](mattpocock-skills/.claude-plugin/plugin.json), not here. If a skill appears/disappears there, the wrapper needs no change — the plugin manifest is loaded from the submodule at install time.

## Constraints

- Never `git add -f` anything inside `mattpocock-skills/` — that path is a submodule; changes should land upstream instead.
- Keep the marketplace manifest's `owner`/`author` pointing at Matt Pocock, not the wrapper maintainer. This repo redistributes; it does not author.
