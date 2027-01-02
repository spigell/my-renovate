# my-renovate

Central Renovate runner and shared Renovate configuration for the `spigell`
GitHub account.

This repository owns the scheduled Renovate workflow and the shared
`default.json` consumed by the GitHub Action.

The shared preset skips routine patch updates for language packages while
keeping minor, major, app, runtime, and vulnerability fix updates.
It labels Dependency Dashboard issues `dependency-dashboard`.

### Waiting period

An update is raised only once its release is 7 days old, so a malicious release
has time to be found and removed. An update still waiting is listed on the
Dependency Dashboard under "Pending Status Checks".

- Security updates and our own packages (`spigell/*`) do not wait.
- Container images do not wait: most registries, `ghcr.io` included, give no
  release date, and Renovate would hold their updates forever. Renovate's own
  image does wait: its release dates are read from npm.
- Lock file maintenance is off. It refreshes indirect packages, and only npm,
  pnpm and Yarn 4.10 or later can check their age. Yarn 1, which the Reforge
  repositories use, cannot, so it could bring in a package published the
  day before. A repository whose package manager can check the age may turn it on
  in its own `renovate.json`: `"lockFileMaintenance": { "enabled": true }`. It
  keeps the 7 days from `default.json`.

### Versions of our own images

An image of spigell/my-images with ordered builds has tags such as
`1.6.4-r164`: the upstream version and a build number that only grows. A rule in
`default.json` lists these images, so that Renovate orders the builds, moves a
`1.5.19-latest` pin to the new form on its own, and never goes back to `-latest`.
The pull request shows the GitHub release of that build, which holds our
changelog. agy is the first image; the others follow when their workflow
publishes the build number.

## Validation

Validate config changes with the Renovate version the runner uses
(`renovate-version` in `.github/workflows/renovate.yaml`, the only place it is
pinned):

```sh
npm run validate                    # default.json, renovate.json, presets/*.json
npm run validate -- default.json    # chosen files
```

From another repository, validate its `renovate.json` with the same version:

```sh
curl -fsSL https://raw.githubusercontent.com/spigell/my-renovate/main/scripts/validate-config.sh | bash -s -- renovate.json
```

A newer Renovate can demand config migrations that the runner's version
rejects, so never validate with an unpinned release. When the runner version
is bumped, migrate the config in the same change.

## Run logs

The job scans mostly private repositories, and the run logs of a public
repository are visible to everyone. Scheduled runs therefore log at `warn`,
and `.github/workflows/delete-renovate-logs.yaml` deletes each run's log as
soon as the run ends (it is skipped while the repository is private). To
debug, dispatch the Renovate workflow with `log_level: debug` and, ideally,
`repositories` set to one repository, then read the log while the run is in
progress.

## Shared presets

The preset files under `presets/` are opt-in additions for repositories that
use the corresponding dependency annotations. Add one or both to a
repository's `renovate.json` with `extends`:

```json
{
  "extends": [
    "github>spigell/my-renovate//presets/dockerfile-managers.json",
    "github>spigell/my-renovate//presets/workflow-managers.json"
  ]
}
```

### `dockerfile-managers`

Adds regex managers for `Dockerfile` `ARG` instructions annotated with
`renovate:` metadata. It supports arguments ending in `_VERSION`, `_GIT_REF`,
or `_IMAGE_TAG`, and also supports paired `_GIT_REF`/`_GIT_SHA` arguments for
updating a Git reference and its commit digest together.

### `workflow-managers`

Adds a regex manager for version keys in YAML files under `.github/workflows`
and `.github/actions`. Keys such as `tool_version` and `cli-version` are
supported when the value includes a `renovate:` annotation.

### `config-image-managers`

Tracks container images in Pulumi stack configs (`Pulumi.<stack>.yaml`) and in
Ansible `host_vars`, `group_vars`, role `defaults` and `vars`, `playbooks` and
`molecule` files. It reads every key that ends in `image` when the line carries
the comment:

```yaml
image: ghcr.io/spigell/agy-workbench:1.6.4-r164@sha256:<digest> # renovate: datasource=docker depName=ghcr.io/spigell/agy-workbench
```

- The digest is optional. `packageName=` and `versioning=` may follow `depName`,
  in this order.
- An image without the comment is not tracked. Leave it out for images that a
  cluster builds into its own registry, because Renovate cannot read them.
- It replaces a repository's own `customManagers` entry for these files: add the
  comments, add the preset and remove the entry in one pull request.

### `platform-versions`

Sets the shared Talos and Kubernetes versions (`allowedVersions` with
`automerge: false`) for our own clusters and the tools that manage them. Add
`"github>spigell/my-renovate//presets/platform-versions.json"` to `extends`.

- **Intended repositories:** `my-talos-homelab`, `my-talos-hcloud`, and
  `my-images`.
- **Do not use in:** `pulumi-talos-cluster` or any other public library. Public
  projects extend `default.json` and follow upstream versions for all users.
- **Raising a version:** Only the operator changes the version values in
  `presets/platform-versions.json`. Once merged, Renovate opens a pull request
  in each opted-in repository that is behind.
- **Multi-minor upgrades:** A cluster upgrades one minor version at a time, so
  a cluster that is more than one minor version behind must be upgraded in
  steps by hand.

### `language-versions`

Node.js 26 and Go 1.27 for our images and CI. Renovate still updates both
within that line. A `go` directive in `go.mod` is not covered: it stays the
project's own choice. The limits are patterns and not ranges, because a range
never matches an image tag with a suffix, such as `26.15.1-bookworm-slim`.

### `tool-versions`

Version limits for Pulumi and for the tools our images and CI install.

- **Pulumi** (the CLI, the core SDKs and the `pulumi-workbench` image) is raised
  only by the operator. Every repository that has a Pulumi program or pins that
  image extends this preset, the public `pulumi-talos-cluster` included:
  `default.json` holds no Pulumi limit. Provider packages such as
  `@pulumi/kubernetes` are not limited.
- **golangci-lint** is set by several repositories and raised only by the
  operator.
- **Helm, werf, the Google Cloud SDK, commitlint, yamllint, mcp-shell and
  mcp-proxy** are tools of the images. Each limit names why it exists and when
  to review it.

Add `"github>spigell/my-renovate//presets/language-versions.json"` or
`"github>spigell/my-renovate//presets/tool-versions.json"` to `extends` in a
repository that sets one of these versions. To raise a limit, change its value
in the preset. Renovate then opens a pull request in each repository that
extends it and is behind.
