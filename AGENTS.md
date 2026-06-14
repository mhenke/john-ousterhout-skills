# AGENTS.md

## What this repo is

A collection of APOSD skills installed via `npx skills add mhenke/john-ousterhout-skills`. No build, test, lint, or typecheck system — all content is Markdown.

## Skills (under `skills/`)

| Skill | Path |
|-------|------|
| aposd (always-on behavioral rules) | `skills/aposd/SKILL.md` |
| aposd-critique (design review) | `skills/aposd-critique/SKILL.md` |
| aposd-audit (design audit) | `skills/aposd-audit/SKILL.md` |
| create-release-workflow | `skills/create-release-workflow/SKILL.md` |

## Editing rules

- **CLAUDE.md** is the source of truth for the 15 behavioral rules. Edit it first.
- Mirror changes to `.cursor/rules/aposd-guidelines.mdc` (body identical to CLAUDE.md).
- Condense changes into `skills/aposd/SKILL.md` (context-aware condensed version).
- Update `CHANGELOG.md` for the next release.

## Path resolution

Bash commands in SKILL.md files use `<SKILL_DIR>` (resolved at runtime from the skill's `location` in the system prompt). Do **not** use bare relative paths like `scripts/critique-storage.mjs` — they fail when the skill is installed globally.

## Tracked source vs local copy

- **Tracked:** `skills/` — commit changes here.
- **Gitignored:** `.agents/skills/` — local install copy. `npx skills add` populates it from `skills/`.

## Reference files

Shared docs live in `skills/<name>/references/`. Root-level `reference/` is canonical; vendored copies are in skill directories for reliable symlink resolution.

## Release process

Follow `skills/create-release-workflow/SKILL.md`:
1. Draft CHANGELOG entry
2. `git tag -a v{NEW_VERSION} && git push origin v{NEW_VERSION}`
3. `gh release create` (extract body from CHANGELOG)
4. Update README install examples to new tag
5. Commit and push

## Repo conventions

- Markdown lint: no trailing whitespace, consistent heading hierarchy.
- ADRs in `docs/adr/` — lowercase, hyphenated names.
- No SemVer guarantee until v1.0.0.
