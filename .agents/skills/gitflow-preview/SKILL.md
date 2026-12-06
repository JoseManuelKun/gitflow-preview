---
name: gitflow-preview
description: Apply the GitFlow Preview branch model when planning, reviewing, or carrying out Git changes in a project that uses feature, preview, development, and production branches.
---

# GitFlow Preview

Use this skill when a project follows GitFlow Preview. First inspect the project's current branch names, remotes, working tree, and local contribution instructions; adapt names only when the project explicitly documents equivalents.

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

## Working safely

- Follow the user's instructions and the project's branch-protection and review process. Do not create or switch branches, rewrite remote history, or push unless authorized by the user or the project's established task instructions.
- Before integration, check for uncommitted changes and preserve them. Do not overwrite collaborators' commits on shared branches.
- Treat resets and force pushes to `preview` as exceptional maintenance actions; explain their effect and use `--force-with-lease` if authorized.
- Run the project's relevant checks before recommending or completing an integration. Preview approval applies to the reviewed state; revalidate after changes.
- Keep feature branches out of `development` until accepted. Keep hotfixes synchronized to `development` so the production correction is not lost in a later release.

For the full workflow, consult the GitFlow Preview guide: <https://github.com/JoseManuelKun/gitflow-preview>.
