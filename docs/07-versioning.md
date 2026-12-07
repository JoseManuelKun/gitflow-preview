# Versioning

GitFlow Preview recommends Semantic Versioning for production releases and pre-release identifiers for approved preview validations and release-candidate builds.

## Semantic Versioning

Production releases SHOULD use SemVer:

```text
vMAJOR.MINOR.PATCH
```

Examples:

```text
v1.0.0
v1.0.1
v1.1.0
```

## Choosing the Version Increment

Choose the increment by comparing the release contents with the latest stable production tag on `master`. Preview and release-candidate tags do not count as stable releases.

| Increment | Use when |
| --- | --- |
| `MAJOR` | The branch model changes incompatibly, so teams must change an existing workflow. |
| `MINOR` | A new backward-compatible capability or optional workflow is added. An installable GitFlow Preview skill is a `MINOR` capability. |
| `PATCH` | Existing guidance is corrected or clarified without changing workflow behavior. |

If a release contains multiple change types, use the highest applicable increment. Do not infer the increment from branch names or commit messages alone; inspect the actual changes.

## Project Tag Preference

Tag use is optional and is controlled by `.gitflow-preview.yml` in the project root:

```yaml
release_tags: enabled
```

Use `release_tags: disabled` to opt out. When the setting is missing, ask the project owner whether tags should be used, then record the answer in this file. Once set, follow the preference without asking on every release. An `enabled` setting applies to formal or approved release milestones; it does not mean tagging every merge or push.

## Preview Versions

Approved preview validations MAY use the `preview` pre-release identifier.

Example:

```text
v1.1.0-preview.1
v1.1.0-preview.2
```

Preview versions SHOULD be created only after a validation state has been approved by QA, product, client review, or another team-defined approval gate.

Preview versions SHOULD NOT be created for every push to `preview`.

Preview versions MUST NOT imply that `preview` is a release source. They identify approved validation states only.

## Release Candidates

Release candidates MAY use the `rc` pre-release identifier.

Example:

```text
v1.1.0-rc.1
v1.1.0-rc.2
```

Release candidates SHOULD be based on `development` after the intended release scope has been accepted and is stable enough for release-candidate review.

## Production Tags

Production tags MUST be created from `master`, after the release changes have been merged there.

Example:

```bash
git checkout master
git pull origin master
git tag -a v1.1.0 HEAD -m "Release v1.1.0"
git push origin v1.1.0
```

Tags SHOULD be annotated and MUST point to the exact approved commit for their stage. Publish only the named tag; avoid `git push --tags` when other local tags may be unpublished.

## Recommended Mapping

| Version | Source | Meaning |
| --- | --- | --- |
| `v1.0.0` | `master` | Production release. |
| `v1.1.0-preview.1` | `preview` | Approved preview validation. |
| `v1.1.0-rc.1` | `development` | Release candidate. |

## Rules

- Tags SHOULD identify approved or formal states, not every push.
- When `release_tags` is `enabled`, use the project preference for applicable release tasks; when it is `disabled`, do not create release tags.
- Release tags SHOULD be annotated, unique, and immutable after publication. If a tag is wrong, create a new version instead of moving the published tag.
- Select the next stable version from the latest stable tag on `master`; preview and `rc` tags are pre-releases and do not advance the stable baseline.
- Production tags MUST be created from `master`.
- Preview tags SHOULD be created from `preview` only after validation approval.
- Release candidates SHOULD be created from `development`.
- Preview tags MUST NOT be promoted directly to production unless the underlying commits have reached `development` and then `master` through the approved flow.
