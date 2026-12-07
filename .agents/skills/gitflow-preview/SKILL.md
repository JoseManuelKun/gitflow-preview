---
name: gitflow-preview
description: Apply the GitFlow Preview branch model when planning, reviewing, or carrying out Git changes in a project that uses feature, preview, development, and production branches.
---

# GitFlow Preview

Use this skill when a project follows GitFlow Preview. First inspect the project's current branch names, remotes, working tree, local contribution instructions, and `.gitflow-preview.yml`; adapt branch names only when the project explicitly documents equivalents.

## Branch roles

- `master` is production.
- `development` is stable integration for accepted work.
- `preview` is a temporary validation surface for QA, visual review, and stakeholder feedback. It is not canonical history.
- `feature/*` isolates a change and normally starts from `development`.
- `hotfix/*` isolates an urgent production fix and normally starts from `master`.

## Allowed change paths

- Validate a feature by merging its original `feature/*` branch into `preview` when validation is useful.
- After acceptance, merge that same `feature/*` branch into `development`.
- Release normal accepted work from `development` to `master`.
- Validate a hotfix in `preview`, synchronize it into `development`, then release it from `hotfix/*` to `master`.
- A critical incident may require releasing a hotfix to `master` before validation and integration; synchronize it into the other branches afterward.

Never merge `preview` into `development` or use `preview` as the source of a production release. If accepted work exists only in `preview`, identify its original source branch and use that branch for integration. Do not guess or reconstruct missing changes silently.

## Release tags

Read `release_tags` from `.gitflow-preview.yml` before release work.

- `release_tags: enabled`: include tags for formal or approved release milestones. Do not tag every merge or push.
- `release_tags: disabled`: do not create release tags.
- If the file or setting is missing or invalid, ask once whether the project wants release tags, then write the answer as `enabled` or `disabled` in `.gitflow-preview.yml`. Follow the saved setting on later tasks without asking again.

When tags are enabled, choose the version increment by comparing the actual release changes with the latest stable production tag on `master`. Ignore `preview` and `rc` tags when finding the stable baseline.

- `MAJOR`: an incompatible change to the branch model that requires teams to alter an existing workflow.
- `MINOR`: a new backward-compatible capability or optional workflow. An installable GitFlow Preview skill counts as `MINOR`.
- `PATCH`: corrections or clarifications that do not change workflow behavior.

For mixed changes, use the highest applicable increment. Do not infer the version from a branch name or commit message alone. If the baseline or impact is ambiguous, ask before tagging.

Use `vMAJOR.MINOR.PATCH-preview.N` for an approved preview snapshot, `vMAJOR.MINOR.PATCH-rc.N` for a release candidate on `development`, and `vMAJOR.MINOR.PATCH` for production on `master`. Tags must point to the exact approved commit for their stage. Create annotated tags and push only the named tag. Never promote a preview tag directly to production.

## Working safely

- Follow the user's instructions and the project's branch-protection and review process. Do not create or switch branches, rewrite remote history, or push unless authorized by the user or the project's established task instructions.
- Before integration, check for uncommitted changes and preserve them. Do not overwrite collaborators' commits on shared branches.
- Treat resets and force pushes to `preview` as exceptional maintenance actions; explain their effect and use `--force-with-lease` if authorized.
- Run the project's relevant checks before recommending or completing an integration. Preview approval applies to the reviewed state; revalidate after changes.
- Keep feature branches out of `development` until accepted. Keep hotfixes synchronized to `development` so the production correction is not lost in a later release.

For the full workflow, consult the GitFlow Preview guide: <https://github.com/JoseManuelKun/gitflow-preview>.
