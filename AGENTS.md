# Repository Guidelines

## Agent instructions
Plain files under `reforge/instructions/` ([index](reforge/instructions/README.md)). Nothing loads them automatically: read the one that fits the change.
- [renovate-guider](reforge/instructions/renovate-guider.md): Troubleshoot and validate the central Renovate runner in `my-renovate`, including the shared `renovate.json`, custom regex managers, Dependency Dashboard states, and runner permissions.

## Repository scope
- This repository owns the central Renovate GitHub Action workflow for the `spigell` account.
- `renovate.json` is the source of truth for shared Renovate behavior used by the scheduled runner.
- `.github/workflows/renovate.yaml` is the source of truth for the central Renovate execution flow and GitHub App token wiring. Its `renovate-version` is the only Renovate version pin.
- Validate config changes with `npm run validate` (`scripts/validate-config.sh`), which runs the strict validator at that pinned version. In another repository, pipe the script from `main` (see README). Never validate with an unpinned or self-chosen Renovate version, and bump the runner version and migrate the config in the same change.
- Run logs are written for a public repository: the job scans mostly private repositories, so scheduled runs log at `warn` and `.github/workflows/delete-renovate-logs.yaml` deletes each run's log when it ends (skipped while the repository is private). Do not raise the scheduled `LOG_LEVEL`; dispatch a run with `log_level: debug` to debug.
- `reforge/` is the source of truth for the `toolchain` area and the Renovate-specific reforge roles. The reforge task registry holds the live copies.

## Reforge area and roles
- Each area looks after its own repositories' dependencies (its `deps-steward` entry, my-reforge-tasks `docs/area-deps.md`) and runs the roles below.
- `reforge/areas/toolchain.yaml`: the `toolchain` area (operator approval of 2027-01-01) for spigell/my-renovate (shared Renovate config, central runner, `reforge/`), spigell/my-images (container images) and spigell/my-shared-workflows (reusable workflows). Once it has a generalist, it takes its work from GitHub: an open issue in these repositories that is on the Tech Board with Area `toolchain` and Status Next and is assigned to `ik-gemini-bot`. It uses no ideas (my-reforge-tasks #758); `idea-refiner` and `issue-refiner` are off until that generalist replaces them. Its other entries are `housekeeping`, `owner`, `deps-steward`, `security-guard` and `kaizen`. It replaced the `renovate` area. The area is a supplier: it publishes versioned images, presets and workflows with release notes, and the repositories that use them take updates through their own Renovate pull requests, so no entry messages another area. `owner` hands work to `kaizen`, `deps-steward` and `security-guard`, and `kaizen` hands agent-instruction issues to `owner`. `deps-steward` remains disabled by the operator’s 2027-01-01 decision, even though my-images now builds pull requests; do not enable it without a new operator decision. The area deploys nothing.
- Shared presets for other areas: a dependency steward adopts only new dependencies. Built-in managers need nothing, a form an opt-in preset already reads gets a `# renovate:` comment and the preset in `extends`, and any other form needs a shared, annotation-driven preset here, which the operator asks for with a GitHub issue; stewards never write custom managers or regexes in their own repositories.
- `reforge/roles/`: `renovate-pin-reviewer` (edits one pin rule from upstream evidence) and `renovate-updater` (the coder of a Renovate update task: it ends as Updated, Nothing to change, or a declared error such as `upstream_blocked`).
- The generic roles (`idea-refiner`, `coder`, `reviewer`) live in my-reforge-tasks, not here.

## Reforge rules
- The shared preset skips routine patch updates for language packages; app and runtime patches, and security fixes, remain enabled. Rules whose `description` starts with `policy:` are standing policy, not pins.
- New repository-specific pins live in the target repository's `renovate.json`. Shared `default.json` keeps account-wide rules, policy rules and existing legacy pins until they are migrated. An account-wide pin requires explicit operator approval.
- Every pin in either location (a packageRule with `allowedVersions` or `enabled: false`, excluding `policy:` rules) must keep its reason in `description` as `<reason>; source: <URL>; review after: YYYY-MM-DD`. A pin that does not follow this format counts as due for review.
- Seed sync applies `reforge/` from `main` within about 2 minutes of a merge; do not upsert by hand. See `reforge/README.md`.
- Seed sync never deletes rows: after removing or renaming a role, area or entry, delete the old row by hand with `task-admin`, once no schedule or open task references it.
