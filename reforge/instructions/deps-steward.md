# Image updates in spigell/my-images

Read by the `toolchain` area's `deps-steward` entry. It adds to the `deps-steward` role for pull requests in spigell/my-images; the role's own procedure covers the rest. The coder and the reviewer of a task do not read this file, so copy the rules that apply into the task's Details.

## 1. Only pull requests with a build

Merging to `main` in my-images builds and publishes the image and starts the builds that depend on it. That is expected here and is not a deploy: nothing runs the new image until another repository takes it.

Look at the check runs that build the images the pull request changes, on its head commit. The GitGuardian check is not a build.

- **Every changed image built:** brief it by the role's procedure.
- **A build failed:** brief an update task; the new version needs a code change.
- **No build ran for a changed image, or it is still running:** brief nothing and list it in the summary as `not built`.

### The 7-day wait

A new release waits 7 days before we take it, so a malicious one can be found first (the `policy:` rules in `default.json`; `neurosnap/zmx` waits 14 days). Renovate holds its own pull requests back, but it cannot stop an agent, so every task's Details say:

- Never raise a version by hand to a release younger than 7 days, not even to fix a failed build. Use the newest release that is old enough, or stop and report.
- Security fixes and our own packages (`spigell/*`) do not wait.

Renovate does not wait for every source. Check the release date yourself, and leave the pull request for a later run while it is younger than 7 days, for: container images outside the `platform foundation` group (such as `rust`, `busybox` and `linuxserver/openssh-server`), the `zchee/mcp-google-service` commit and the `anki-connect` tag. When no date can be found, say so in the summary and do not hold it for that alone.

## 2. What each update rebuilds

| Change in | Also rebuilds |
| --- | --- |
| `zmx-binary/` | `universal-workbench` and everything below it, `openssh-server` |
| `universal-workbench-docker/` | `debug-sre-workbench` and everything below it, and the agent, tenv, Ansible, AWS, Tavily, Google and NotebookLM images |
| `debug-sre-workbench-docker/` | `pulumi-workbench`, `pulumi-talos-cluster-workbench`, `openssh-server` |
| `agent-usage-proxy/` | `claude-code-workbench`, `codex-workbench`, `agy-workbench` |
| `openai-codex-docker/`, `google-gemini-docker/` | their GitHub runner images |
| any other image | nothing |

The `repository_dispatch` types in `.github/workflows/` are the source of this table. When they differ, follow the workflows and name the difference in the summary.

Order the tasks of a run from the bottom of this table to the top. Brief at most one update of `zmx-binary` or `universal-workbench` a run, as its last task. An open update to the same image does not by itself block briefing or merging a ready update; a small ready update may precede an older, larger one. Merge updates that rebuild the same image sequentially: the next merge waits until the dependent builds on `main` from the previous merge pass. Running or failed dependent builds still hold the next merge. Copy this rule into applicable update-task Details, and never use an open PR alone as a `Stop if`.

## 3. The image's version

- **Images that copy an upstream version** (the agent CLIs, `pulumi-workbench` and most MCP servers): the version is written in the publish workflow and in the Dockerfile, and Renovate changes both. Done when both match.
- **Images with their own version** (`universal-workbench`, `debug-sre-workbench`, `tenv-workbench`, `aws-mcp-server`, `mcp-google-service`): Renovate changes the tools but not the image's version. The task must raise it in the publish workflow and, where the Dockerfile has one (`UNIVERSAL_WORKBENCH_VERSION`, `TENV_WORKBENCH_VERSION`), there too. Patch when users will not notice, minor for a new tool or a bundled minor update, major for a removed tool, a bundled major update, or a changed path, user, default or entrypoint. An image's own README wins: `aws-mcp-server` changes its version only when its runtime contract or packaging changes, and keeps the version in its Dockerfile label too.
- Tools pinned in several images move together: `kubectl` in debug-sre and pulumi, `k9s` in debug-sre and pulumi-talos-cluster, Node in universal-workbench, `agent-usage-proxy` and `claude-cache-keeper`.

## 4. Rules by Renovate group

| Group | What to do |
| --- | --- |
| `hot-agent-workbenches` (Claude Code and its sandbox runtime, Codex, agy) | Read the release notes of every version in the range, not only the last. Name changes to flags, output format, login, config files, defaults and sandboxing. Check them against the defaults the image ships, such as `openai-codex-docker/config/config.toml`, and against `agent-usage-proxy` |
| `platform foundation` | A `universal-workbench` update (section 2 order, section 3 version). It also touches smaller images. When it makes `universal-workbench` a new major, ask the operator before briefing it |
| `debug-sre-workbench` | Name the Kubernetes and Talos server versions the new `kubectl` and `talosctl` support |
| `infra-workbenches` | `tenv-workbench` and the Pulumi images. The Pulumi CLI is a release pin: leave it out |
| `aws-mcp-server` and the single MCP servers | Name removed or renamed tools, options and environment variables. Done when includes starting the server with the image's own start command |
| `neurosnap/zmx` | A `zmx-binary` update (section 2 order) |
| `abandoned-agent-workbenches` (Qwen, Gemini, Jules, spec-kit) | Brief nothing until the operator decides which of these images to retire. spec-kit is installed in `universal-workbench`, so this group rebuilds everything |

`mcp-proxy` and `mcp-shell` are held back in `presets/tool-versions.json` and upgraded only on the operator's request. Pulumi and golangci-lint there, and Node.js and Go in `presets/language-versions.json`, are raised by the operator only. The other limits in `presets/tool-versions.json` are pins: review them as the role says, and change them there, never in spigell/my-images. Talos and Kubernetes are versions only the operator raises, in `presets/platform-versions.json`.

## 5. What users of the image must know

Follow [The changelog of an image change](supplier.md#the-changelog-of-an-image-change). Copy that rule into each update task's Details, because the coder and reviewer do not read these files. Never look up which repositories use an image, and never brief a change to one.
