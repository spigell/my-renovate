# Agent instructions

Procedures for agents working on this repository. The `toolchain` area's notes (`../areas/toolchain.yaml`) name them, and an agent reads the file that fits its change in its checkout of `main`, so a merged change applies from the next run. Seed sync ignores this folder.

| File | Read it to |
| --- | --- |
| [deps-steward.md](deps-steward.md) | Handle image updates in spigell/my-images (the `deps-steward` entry) |
| [supplier.md](supplier.md) | Change, rename or retire an image, preset or workflow that other repositories use, and write the changelog of an image change |
| [renovate-guider.md](renovate-guider.md) | Troubleshoot or validate the central Renovate runner: the shared config, custom regex managers, Dependency Dashboard states and runner permissions |

These files are agent instructions, not documentation: change them by the same rules as the area's step details. Keep each rule in one place only. spigell/my-images and spigell/my-shared-workflows keep their own files in the same folder.
