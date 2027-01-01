# Reforge definitions for Renovate and the toolchain

The `toolchain` area and the Renovate-specific reforge roles. This directory is the source of truth; the
reforge task registry holds the live copies.

Each area looks after its own repositories' dependencies. The reforge area's
`deps-steward` entry (spigell/my-reforge-tasks `docs/area-deps.md`) runs
`renovate-updater` and `renovate-pin-reviewer` for the reforge repositories: it lands their Renovate
PRs that need code (majors, red minor and patch updates) and reviews their due
`renovate.json` pins. Renovate itself keeps running as the central job in this
repository.

- `areas/toolchain.yaml`: the `toolchain` area, approved by the operator on
  2027-01-01. It covers spigell/my-renovate (the shared Renovate config, the
  central runner and `reforge/`), spigell/my-images (the container images) and
  spigell/my-shared-workflows (the reusable workflows), and it replaced the
  `renovate` area on 2027-01-01.

  | Entry | Cron | Enabled | `allow.messages` |
  | --- | --- | --- | --- |
  | `issue-refiner` | `5 * * * *` UTC | yes | none |
  | `idea-refiner` | `*/10 * * * *` UTC | no | none |
  | `housekeeping` | `20 */6 * * *` UTC | yes | `operator` |
  | `owner` | `0 7 * * *` Asia/Bangkok | yes | `operator`, `toolchain/kaizen`, `toolchain/deps-steward`, `toolchain/security-guard` |
  | `deps-steward` | `0 5 * * *` UTC | no | `operator` |
  | `security-guard` | `50 4 */3 * *` UTC | yes | none |
  | `kaizen` | `0 9 * * *` UTC | yes | `operator`, `toolchain/owner` |

  The area is a supplier (operator, 2027-01-01): it publishes images, presets
  and workflows with clear versions and release notes, and does not track,
  message or edit the repositories that use them. Each of those takes an
  update through its own Renovate pull request, and its own area adapts the
  code. A retired image stops being built, and its published versions stay.
  my-images does not yet give each build its own version or write release
  notes; that is work for the area's first issues.

  **Giving it work.** Open an issue in one of the three repositories, put it on
  the Tech Board with Area `toolchain`, assign it to `ik-gemini-bot` and move it
  to Next. `issue-refiner` turns it into a task, sub-issues or a question, and
  the last pull request closes it. Unassign the bot or move the card back to
  Inbox or Backlog to take it back (my-reforge-tasks
  `docs/proposals/github-issue-intake.md`). For work one entry covers, send that
  entry a focus.

  The area uses no ideas, because they are being removed (my-reforge-tasks
  #758). `idea-refiner` stays, switched off, only because Reforge still requires
  the entry; a later migration replaces both refiners with one generalist. Work
  too big for kaizen is a question to the operator. The owner may fire `kaizen`, `deps-steward` and `security-guard`.
  `deps-steward` stays off until my-images builds its Renovate pull requests:
  its publish workflows ignore `renovate/**` and none runs on `pull_request`,
  so an update task would merge an unbuilt image. The area deploys nothing.
  Shared presets for other areas: a dependency steward adopts only new
  dependencies. A built-in manager needs nothing, a form an opt-in preset
  already reads gets a `# renovate:` comment and the preset in `extends`, and
  any other form needs a shared, annotation-driven preset here, which the
  operator asks for with a GitHub issue. Stewards never write custom managers or regexes in
  their own repositories.
- `instructions/`: agent procedures as plain files, which the `toolchain` area's
  notes point to. Seed sync ignores them.
- `roles/renovate-pin-reviewer.yaml`: reviews one pin from upstream evidence
  and edits only that rule.
- `roles/renovate-updater.yaml`: the coder of a Renovate update task. It ends
  as Updated (commit), Nothing to change (`no_changes`, the PR merges as it
  is), or a declared error (`upstream_blocked`, `needs_operator`,
  `external_unavailable`).

The `renovate-onboarding`, `renovate-deps` and `renovate-pins` schedules and
the old guest `renovate` area were removed on 2026-10-20 (#69); the area came
back on 2026-10-24 scoped to this repository, and `toolchain` replaced it on
2027-01-01. The `renovate-onboarder` and
`renovate-applier` roles, used only by the onboarding schedule, were removed
with this change.

New repository-specific pins live in the target repository's `renovate.json`.
Shared `default.json` keeps account-wide rules, policy rules and existing
legacy pins. An account-wide pin needs explicit operator approval. Every pin in
either location (a packageRule with `allowedVersions` or `enabled: false`,
excluding standing rules whose description starts with `policy:`) carries its
reason in `description`: `<reason>; source: <URL>; review after: YYYY-MM-DD`.

Seed sync applies these files: merging a change to `main` puts it in the
registry within one sync interval (2 minutes by default), see
my-reforge-tasks `docs/seed-sync.md`. The sync never deletes a row, so a
removed or renamed entry must be deleted by hand with `task-admin registry
role delete --name <id>` or `task-admin schedule delete --name <name>`.
