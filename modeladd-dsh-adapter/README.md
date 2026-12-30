# ModelAdd DSH adaptation (patch-only)

This repository contains a small DSH compatibility/safety patch and installation notes. It does **not** mirror ModelAdd's upstream JavaScript scripts.

## Install

1. Download the official ModelAdd skill package from <https://modeladd.com/skill/install.zip>.
2. Extract its `modeladd/` directory under your DSH skills directory, usually `~/.dsh/skills/`.
3. From the parent skills directory, check and apply this patch:

   ```sh
   patch --dry-run -p1 -i modeladd-dsh-adaptation.patch
   patch -p1 -i modeladd-dsh-adaptation.patch
   ```

4. Start a new DSH session if the `modeladd` skill is not immediately available.

The patch was generated against the official archive downloaded for this release (archive SHA-256: `51ad0dc1fedb5fa7c25116f763c869ee9c5180b83ff4ad63aea89ce8b7b7b088`). If the official package has changed, the dry run may fail; stop and do not force-apply it.

## Scope and safety

- Supports the upstream script's named targets: WorkBuddy, Qoder, Codex, and Claude Code Desktop. It does not configure DSH/dsh-go itself.
- The upstream script stores and reads ModelAdd session credentials in `~/.modeladd/session.json`; Codex/Claude Code credential helpers may read the key locally. Never reveal or upload that file.
- Setup/sync changes a chosen supported client's configuration. Installing a client, login approval, redeeming a code, or any payment/account-changing action requires separate explicit consent.
- The upstream downloadable archive did not include a license file. This patch-only repository avoids republishing its scripts; consult ModelAdd's current terms and support for any broader redistribution rights.

## Upstream

- Skill/package: <https://modeladd.com/skill/modeladd/SKILL.md>
- Terms: <https://modeladd.com/legal/terms>
