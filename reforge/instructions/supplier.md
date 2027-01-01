# Supplying images, presets and workflows

The `toolchain` area works like an outside supplier (operator, 2027-01-01). It publishes with clear versions and release notes. The repositories that use its work take an update through their own Renovate pull requests and adapt their own code. No task here may depend on knowing who uses an image, a preset or a workflow.

## What an image change owes its users

- A version of its own for every build, rebuilds on a new base included.
- A release note that marks a breaking change: a removed tool, a renamed path, a changed default, user or entrypoint.

spigell/my-images has neither yet: rebuilds reuse `<version>-latest` and there are no release notes. Until they exist, name every breaking change in the task's Report.

## Retiring an image

Announce it in the image's release note, then stop its builds. Its published versions stay in the registry, so nothing that uses them breaks. Deleting published versions needs explicit operator approval.

## Another repository's Renovate config

A repository's own `renovate.json` belongs to that repository's area. This area changes only `default.json` and the opt-in files in `presets/`; the repository adopts a preset itself.
