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
├── org-inherited-config.json   # Auto-applied to all org repos
└── README.md
```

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
