# Agent instructions for renovate-config

This repository holds the organization-wide [Renovate](https://docs.renovatebot.com/)
configuration for the `projectcapsule` GitHub organization. Renovate loads
`org-inherited-config.json` as [inherited config](https://docs.renovatebot.com/config-overview/#inherited-config)
for **every repository in the org**, before that repository's own `renovate.json`.
A change merged here affects every repository's next Renovate run. Treat each
change as an org-wide rollout.

**Every change to `org-inherited-config.json` must update `README.md` in the
same change.** This includes added, removed, or changed settings, package rules,
groups, release ages, and disabled packages. The "Baseline configuration" section
must describe the config exactly as it is committed. A config change without the
matching README update is incomplete. If a change has no effect on the README,
say why in the handoff.

## Files

| File | Purpose |
| --- | --- |
| `org-inherited-config.json` | The inherited baseline. Renovate finds it by convention (`{{parentOrg}}/renovate-config`), so do not rename the file or the repository. |
| `README.md` | Human documentation of how inheritance works and what the baseline contains. The "Baseline configuration" section must match `org-inherited-config.json`. |
| `renovate.json` | This repository's own Renovate config. It extends `customManagers:githubActionsVersions` so the pinned `RENOVATE_VERSION` in the workflow is updated. It is not inherited by other repositories. |
| `.github/workflows/validate.yml` | Runs `renovate-config-validator --strict` on both config files for pull requests and pushes to `main`. Keep actions pinned to commit digests and the Renovate version pinned with its `# renovate:` comment. |
| `default.json` | Not present. Add it only if a shareable, opt-in preset is explicitly requested. |

## What belongs in the baseline

- Put settings here only when they are shared across the org's repositories,
  such as `capsule`, `capsule-proxy`, and `resource-permits`. Before you add,
  change, or remove a setting, compare it with those repositories' `renovate.json`
  files (sibling checkouts under `../`, when available).
- Keep repository-specific behavior in the repository's own `renovate.json`.
  This includes custom regex managers tied to a specific Makefile or
  `devbox.json` variable, MicroShift version lines, and package rules for
  dependencies only one repository uses.
- A rule may target files or tools that some repositories don't have, such as
  Devbox or Flux. That is fine when it matches nothing there and causes no side
  effects. Check that the rule is inert in repositories that lack those files.
- Inheritance order: repository settings override the baseline. Repository
  `packageRules` are appended after the inherited ones, so they win on conflicts.
  Design baseline rules so that a repository can override them with one later rule.
- When a baseline change makes settings in a repository's `renovate.json`
  redundant or contradictory, list the affected repositories and settings in
  your handoff. Do not edit other repositories unless asked.

## Invariants to preserve

- **Release age:** `minimumReleaseAge: "14 days"` for `github-actions`, `flux`,
  `gomod`, `dockerfile`, `docker-compose`, `devbox`, and `custom.regex`; no delay
  for `helmv3` and `helm-values`. Explain any change to this supply-chain delay.
- **Digest pinning:** `helpers:pinGitHubActionDigests` stays enabled. Exceptions
  such as `revanite-io/pvtr-publish-results` must keep a `description` stating
  why the package is excluded or not pinned.
- **Devbox sync:** every update to `devbox.json` and `devbox.lock` goes through
  the `devbox-toolchain` group with `rebaseWhen: "behind-base-branch"`, so
  `devbox.lock` is regenerated with `devbox.json`. Do not split Devbox updates
  across groups or managers in ways that let the two files diverge.
- **Commits:** keep semantic commits (`semanticCommitType: feat`), the
  `renovate` label, and `baseBranchPatterns: ["main"]`. Repository CI and
  release tooling depend on them.
- Do not use deprecated options such as `fileMatch` or `baseBranches`. Use
  `managerFilePatterns` and `baseBranchPatterns`.

## Conventions

- JSON with 2-space indentation, one array element per line, and a trailing
  newline. Keep `$schema` first.
- Give every `packageRules` entry a `description` that states its intent and,
  for disabled or exceptional packages, the reason.
- Prefer built-in Renovate presets and options over custom regex managers.
- Keep changes focused. Do not reorder or reformat unrelated rules.

## Validation

Run these before handing off a change:

1. `python3 -m json.tool org-inherited-config.json >/dev/null` checks the JSON syntax.
2. `npx --yes --package renovate -- renovate-config-validator --strict org-inherited-config.json renovate.json`
   validates options against the Renovate schema. The `Validate` workflow runs
   the same check on every pull request. If it cannot run locally (no network or
   Node.js), say so explicitly and rely on the workflow result; JSON syntax alone
   does not validate the config.
3. For behavior changes, reason through the effect on each affected repository.
   Optionally, preview the result with a dry run against a fork or test repository
   (`renovate --dry-run=full` with `RENOVATE_TOKEN`). Never run Renovate against
   the org's real repositories without being asked.
4. Confirm `README.md` was updated for every config change (required, see the
   top of this file). Compare each table in "Baseline configuration" against
   `org-inherited-config.json`.
5. Run `git diff --check` and review the full diff.

## Review and handoff

For every change, report:

- **Impact:** which repositories and managers change behavior, including PR
  volume, grouping, and timing.
- **Security:** effects on supply-chain protections (release age, digest
  pinning, disabled packages) and on which update sources are trusted.
- **Validation:** the commands run, their results, and any checks that could
  not run.
- **Documentation:** the `README.md` sections updated to match the config change.

Commit with Conventional Commit messages (for example, `feat: ...` or `fix: ...`),
matching the repository history. Commit or push only when asked.
