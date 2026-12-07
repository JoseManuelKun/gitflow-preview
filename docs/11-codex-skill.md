# Codex Skill

GitFlow Preview includes a reusable Codex skill at `.agents/skills/gitflow-preview/`. It teaches Codex the branch roles, approved change paths, and safety rules in this workflow.

## Configure Release Tags

This repository opts into release tags in `.gitflow-preview.yml`:

```yaml
release_tags: enabled
```

Copy this setting to a target project only if that project also wants release tags. Use `release_tags: disabled` to opt out. If the setting is absent, the skill asks once and records the choice in the project's `.gitflow-preview.yml` file. See [Versioning](07-versioning.md) for the tag formats and version-increment rules.

## Install in a project

Copy the `gitflow-preview` skill directory into the target project's `.agents/skills/` directory. From the target project's root, after cloning this repository alongside it:

### PowerShell

```powershell
New-Item -ItemType Directory -Force .agents/skills | Out-Null
Copy-Item ../gitflow-preview/.agents/skills/gitflow-preview .agents/skills/gitflow-preview -Recurse -Force
```

### macOS or Linux

```sh
mkdir -p .agents/skills
cp -R ../gitflow-preview/.agents/skills/gitflow-preview .agents/skills/
```

Adjust `../gitflow-preview` to the location where you cloned this repository. Commit `.agents/skills/gitflow-preview/SKILL.md` to the target project so the team shares the same workflow guidance. Codex discovers project skills from `.agents/skills/`.

## Update

Repeat the copy command when this repository changes the skill. Review the diff in the target project before committing it.

## Scope

The skill provides instructions; it does not create branches, configure branch protection, or change CI/CD. Keep project-specific branch protections and deployment configuration in the target project's own documentation and settings.
