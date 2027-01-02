# Renovate Guider (Central Configuration)

## Purpose
This file provides procedural knowledge for maintaining, troubleshooting, and locally testing the central Renovate execution flow and shared configuration rules housed in the `my-renovate` repository.

## Instructions

### 1. Core Sources of Truth
* `default.json`: The runner's `configurationFile` and the preset that `github>spigell/my-renovate` resolves to. It holds the shared behavior and defines no custom managers. It is the shared preset that skips routine language package patches while preserving app, runtime, and vulnerability fix updates. It keeps account-wide rules, policy rules and existing legacy pins until they are migrated; `policy:` rules are excluded from pin reviews.
* Target repository `renovate.json`: Extends the central preset and holds new pins that apply only to that repository. Keep its `extends` when adding a packageRule. Review pins here and in `default.json`; an account-wide pin in `default.json` requires explicit operator approval.
* `presets/*.json`: Opt-in presets that a repository adds to its `extends` as `github>spigell/my-renovate//presets/<name>.json`. `dockerfile-managers.json`, `workflow-managers.json`, `config-image-managers.json` and `javascript-image-managers.json` add custom regex managers; `language-versions.json`, `tool-versions.json` and `platform-versions.json` add version limits.
* `renovate.json`: This repository's own config; it holds only the schema declaration.
* `.github/workflows/renovate.yaml`: Controls the scheduled execution, token generation, and runner environment.

### 2. Custom Regex Managers
The custom regex managers live only in the opt-in presets under `presets/`; `default.json` has none. When troubleshooting a missed update, first confirm the target repository's `extends` lists the preset, then verify the line matches its rule. Every manager reads only lines with a `# renovate: datasource=<datasource> depName=<name>` annotation (`//` in JavaScript):

* **`dockerfile-managers.json`:** `Dockerfile` `ARG` variables ending in `_VERSION`, `_GIT_REF`, or `_IMAGE_TAG`, and paired `_GIT_REF`/`_GIT_SHA` arguments that update a Git reference and its commit digest together.
* **`workflow-managers.json`:** YAML keys ending in `version`, such as `tool_version` and `cli-version`, under `.github/workflows` and `.github/actions`.
* **`config-image-managers.json`:** Keys ending in `image` in Pulumi stack configs (`Pulumi.<stack>.yaml`) and Ansible `host_vars`, `group_vars`, role `defaults` and `vars`, `playbooks` and `molecule` YAML files; the digest is optional.
* **`javascript-image-managers.json`:** Image string literals pinned by digest in `scripts/build-runtime-images.mjs`.
* **Brittleness:** Ensure any modifications to custom manager regexes end with `\s*(?:\n|$)` so they tolerate trailing spaces and missing EOF newlines.

### 3. Validating the Central Config
Always run the validator against the shared config before testing behavior or pushing changes:

`npm run validate`

It runs `scripts/validate-config.sh`: the strict validator at the Renovate version the runner uses (`renovate-version` in `.github/workflows/renovate.yaml`), on `default.json`, `renovate.json` and `presets/*.json`. Never validate with an unpinned or self-chosen version: a newer Renovate can demand migrations the runner's version rejects (for example `dependencyDashboardLabels` against `dependencyDashboard.labels` in Renovate 44).

When changing a local pin, validate the target repository's `renovate.json` from that repository:

`curl -fsSL https://raw.githubusercontent.com/spigell/my-renovate/main/scripts/validate-config.sh | bash -s -- renovate.json`

### 4. Local Dry Runs with Target Repository
To test Renovate against a specific target repository (e.g., `/spigell-reforge-ai/my-shared-infra/my-images`) and see its proposed updates, you must navigate into that repository's directory. This ensures Renovate correctly identifies the local context and its `renovate.json` configuration.

#### Steps:
1. **Navigate to the target repository:**
   `cd /spigell-reforge-ai/my-shared-infra/my-images`

2. **Temporarily inline the central config rules:**
   Because `platform=local` does not support fetching remote `extends` (like `github>spigell/my-renovate`), you must temporarily copy the rules it needs from `default.json` and from each preset in its `extends` (custom managers, package rules) directly into the target repository's `renovate.json` for the duration of the test.

3. **Run Renovate in dry-run mode at the runner's version:**
   Use the `renovate-version` from `.github/workflows/renovate.yaml` in my-renovate, the same pin `npm run validate` reads; never an unpinned or self-chosen release:
   ```bash
   version=$(curl -fsSL https://raw.githubusercontent.com/spigell/my-renovate/main/.github/workflows/renovate.yaml | sed -n 's/^[[:space:]]*renovate-version:[[:space:]]*\([0-9][0-9.]*\).*/\1/p' | head -n 1)
   if [[ "$version" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
     LOG_LEVEL=debug npm exec --yes --package "renovate@${version}" -- renovate --platform=local --dry-run=full --print-config=true
   else
     echo "cannot read renovate-version; not running an unpinned Renovate" >&2
     false
   fi
   ```
   If the version cannot be read, stop and fix that first; an empty version would make npm resolve `renovate@` to the newest release.

4. **Restore the `extends` configuration:**
   After a successful local check, remove the temporarily inlined rules and ensure the repository's `renovate.json` includes the central config for hosted execution:
   ```json
   {
     "extends": [
       "github>spigell/my-renovate"
     ]
   }
   ```

#### Notes:
* Replace `/spigell-reforge-ai/my-shared-infra/my-images` with the actual path to your target repository.
* The `--platform=local` flag tells Renovate to operate on the local filesystem.
* `--dry-run=full` shows all proposed changes without applying them.
* `--print-config=true` displays the resolved Renovate configuration for debugging.
* Search the output strictly for `Detected dependencies`, `extractVersion`, `newVersion`, and `packageFiles with updates` to ensure your changes correctly parsed the targeted files and the combined config resolved as expected.

### 5. Debugging the Central Runner Workflow
If local validation passes but the hosted pipeline fails, or PRs do not appear:

* **GitHub App Permissions:** Confirm the app token has workflow write permissions if PRs modifying `.github/workflows/*` are failing to push.
* **Rate Limits:** Note that `prHourlyLimit` is set to `0` in `default.json`. If PRs are missing, check the Dependency Dashboard for blocked or ignored updates and pending branch states.
* **Workflow Logs:** Scheduled runs log at `warn`, and `delete-renovate-logs.yaml` deletes each run's log when it ends once the repository is public. To debug, dispatch `renovate.yaml` with `log_level: debug` (and `repositories` set to the one repository), then read the log with the `github-actions-debugger` skill while the run is still in progress. Search for `Config validation`, `no-work`, `prNo`, `dependencyDashboard`, and push errors. Never paste a private repository's log content into a public issue or PR.
