# renovate-config

Organization-wide [Renovate](https://docs.renovatebot.com/) configuration for the **capsule** GitHub organization.

This repository uses Renovate's [inherited config](https://docs.renovatebot.com/config-overview/#inherited-config) feature. Renovate reads `org-inherited-config.json` from here and applies it to **every repository in the org** before it reads that repository's own config. You don't need to set anything up per repository to get the baseline behavior.

---

## How it works

Renovate resolves config in this order. Later layers override earlier ones:

```
Renovate defaults
  └─ Global / bot config (Mend app or self-hosted admin)
      └─ org-inherited-config.json   ← this repo
          └─ <repo>/renovate.json     ← per-repository overrides
```

- **`org-inherited-config.json`**: the baseline applied to every repo in the org. Renovate finds it by convention (`{{parentOrg}}/renovate-config`), so this repo's name and the file name must stay as they are.
- **`default.json`** (optional): a shareable preset. A repository can opt into it explicitly with `extends`, or other orgs and teams can reuse it.

> [!IMPORTANT]
> Changes merged to the default branch take effect on the **next Renovate run of every repo in the org**. Review them carefully.

---

## Repository layout

```
.
├── .github/workflows/
│   └── validate.yml            # Runs renovate-config-validator on PRs and main
├── AGENTS.md                   # Instructions for coding agents
├── org-inherited-config.json   # Auto-applied to all org repos
├── renovate.json               # This repository's own Renovate config
└── README.md
```

### Validation

The `Validate` workflow runs `renovate-config-validator --strict` against `org-inherited-config.json` and `renovate.json` on every pull request and on pushes to `main`. `--strict` also fails on deprecated options that Renovate would migrate. Run the same check locally:

```sh
npx --yes --package renovate -- renovate-config-validator --strict org-inherited-config.json renovate.json
```

---

## Baseline configuration

`org-inherited-config.json` holds the settings shared by the org's repositories (`capsule`, `capsule-proxy`, `resource-permits`). Rules for files or tools a repository doesn't use simply match nothing there.

### General behavior

| Setting | Value | Effect |
| --- | --- | --- |
| `extends` | `config:recommended`, `:dependencyDashboard`, `helpers:pinGitHubActionDigests` | Renovate's recommended defaults, a Dependency Dashboard issue, and GitHub Actions pinned to commit digests. |
| `baseBranchPatterns` | `main` | Only `main` receives updates. |
| `prHourlyLimit`, `prConcurrentLimit`, `branchConcurrentLimit` | `0` | No limits on PR or branch creation. |
| `semanticCommits`, `semanticCommitType`, `commitMessageLowerCase` | `enabled`, `feat`, `auto` | Conventional Commit messages such as `feat(deps): ...`. |
| `ignorePaths` | `docs` | Dependencies under `docs/` are ignored. |
| `labels` | `renovate` | Every Renovate PR is labeled `renovate`. |
| `postUpdateOptions` | `gomodTidy`, `gomodUpdateImportPaths` | `go mod tidy` runs and import paths are rewritten on Go module updates. |
| `flux.managerFilePatterns` | `/^.*flux\.yaml$/` | Flux resources are detected in `*flux.yaml` files. |
| `devbox` | enabled, with lock file maintenance | `devbox.json` packages are updated and `devbox.lock` is refreshed periodically. |

### Grouping

| Group | Matches | Notes |
| --- | --- | --- |
| `all-ci-updates` | `github-actions` and `flux` updates (major, minor, patch) | One PR for CI and Flux changes. |
| `devbox-toolchain` | Every update in `devbox.json` / `devbox.lock` | Package bumps and versions pinned in `devbox.json` env vars share one PR, so `devbox.json` and `devbox.lock` stay in sync. The branch is rebased, and `devbox.lock` regenerated, whenever `main` moves (`rebaseWhen: behind-base-branch`). Lock file maintenance remains a separate PR that only touches `devbox.lock`. |

### Release age

| Managers | `minimumReleaseAge` |
| --- | --- |
| `github-actions`, `flux`, `gomod`, `dockerfile`, `docker-compose`, `devbox`, `custom.regex` | `14 days` |
| `helmv3`, `helm-values` | none (updated immediately) |

### Disabled packages

| Package | Reason |
| --- | --- |
| `sigstore/cosign-installer` | Managed manually. |
| `revanite-io/pvtr-publish-results` | grc.store requires the trusted publisher's `v1` tag in its OIDC identity, so it must not be updated or pinned to a digest. |

### What stays in each repository

Repository-specific custom managers and rules belong in that repository's `renovate.json`. Examples include the MicroShift and Makefile regex managers in `capsule` and the `NWA_VERSION`/`CRDOC_VERSION` managers in `devbox.json`. Settings a repository sets override the baseline. Its `packageRules` are applied after the inherited ones, so they win on conflicts.

---

## Using this config in a repository

### Default: do nothing

If Renovate is installed for the org, every repository inherits `org-inherited-config.json` automatically. When `onboarding` is disabled in the inherited config, repos don't need a `renovate.json` at all.

### Overriding settings in a single repository

Add a `renovate.json` (or `.github/renovate.json`) to the repo. Anything you set there overrides the inherited baseline:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "schedule": ["before 6am on monday"],
  "packageRules": [
    {
      "matchPackageNames": ["some-noisy-package"],
      "enabled": false
    }
  ]
}
```

## Ownership

Maintained by the platform/DevOps team. Open an issue or PR in this repository for questions or change requests.
