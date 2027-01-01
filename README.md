# Dependency updates

This repository previously hosted the shared Renovate preset for Promptfoo.
Each repository now configures [Dependabot version updates](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuring-dependabot-version-updates)
in its own `.github/dependabot.yml` on the default branch.

For a new repository, start with [this repository's GitHub Actions configuration](.github/dependabot.yml)
and add an entry for each package ecosystem and directory that contains a manifest.
Keep repository-specific compatibility limits and release cooldowns with those entries.

The legacy `default.json` disables Renovate for repositories that still reference the preset.
Remove it once those repositories have migrated, including any archived projects that return to service.
