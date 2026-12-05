<!--
##
# (c) 2021-2026
#     Cloud Ops Works LLC - https://cloudops.works/
#     Find us on:
#       GitHub: https://github.com/cloudopsworks
#       WebSite: https://cloudops.works
#     Distributed Under Apache v2.0 License
#
-->

# Xcode App Template

## Agent command policy

Use the Tronador CLI (`tronador-cli`, executable `tronador`) directly for
project setup, documentation, template upgrades, and version operations:

- Run `tronador readme build` to render README output. If committed target/dependency
  documentation also needs refresh, run `tronador docs targets` first.
- Use `tronador versions` for branch and version workflows. Before starting a
  feature, verify that the active GitVersion configuration declares the intended
  `# Agents: WayOfWork=...` policy. Missing or contradictory metadata is a blocker
  except for the [canonical template-source release path](#canonical-template-source-releases).
  `tronador versions feature start "<slug>"` starts from `develop` for GitFlow and
  from the configured primary branch for GitHub Flow or trunk-based development.
  Use the matching `publish` and `finish` subcommands, and use
  `tronador versions tag --publish` when creating and publishing a version tag.
- For destructive cleanup after a verified merge, use
  `tronador versions feature purge ... --allow-network`,
  `tronador versions hotfix purge ... --allow-network`, or
  `tronador versions release purge ... --allow-network`. Fail closed if the
  WayOfWork policy, merge evidence, authentication, or remote state is missing or
  contradictory; do not fall back to Make. For a GitFlow release merged into
  `support/*`, the release must also be back-integrated into `develop` before purge;
  otherwise Tronador intentionally refuses deletion. CI jobs must install the CLI first with
  `uses: cloudopsworks/install-tronador-cli@v1`.
- Run `tronador project version --generate --yes` only after verified GitHub-template
  or source-owner policy explicitly makes `_VERSION` writable. When authorized, the
  command only writes the guarded file; review, stage, and commit it through the normal
  feature-branch and pull-request flow. In downstream implementations `_VERSION` remains
  a protected template marker; marker presence or inherited prose never grants authority.

This repository is the **CloudOps Works Xcode application template** for bootstrapping a new iOS application with an Xcode project skeleton, GitHub Actions workflows, and CloudOps Works CI/CD delivery wiring already in place.

Use this template when you want a repository that already includes:

- an Xcode project skeleton (rename from the example `I am Groot` app)
- CloudOps Works CI/CD configuration under `.cloudopsworks/`
- GitHub Actions workflows for PR builds, main builds, device testing, and cleanup
- deployment inputs for AWS Device Farm and GCP Firebase Test Lab
- device test scripts under `device_tests/` and a `UITests` target
- Dual GitVersion presets (GitFlow and GitHub Flow)
- optional security scanning via Snyk, Semgrep, and SonarQube

---

## What gets generated from this template

### Application scaffold
- `I am Groot/` — main application source (rename to your app name)
- `I am Groot.xcodeproj/` — Xcode project file (rename)
- `I am GrootUITests/` — UI test target (rename)
- `device_tests/` — device test scripts
- `Makefile` — deprecated compatibility wrappers for version operations

### Delivery scaffold
- `.cloudopsworks/cloudopsworks-ci.yaml` — repository governance and deployment routing
- `.cloudopsworks/vars/inputs-global.yaml` — global Xcode config, cloud target, Apple Developer settings
- `.cloudopsworks/vars/inputs-XCODE-ENV.yaml` — per-environment Xcode build and device configuration
- `.cloudopsworks/vars/preview/` — preview environment configuration fragments
- `.cloudopsworks/_VERSION` — template version tracked by release automation
- `.cloudopsworks/gitversion_gitflow.yaml` — GitFlow reference configuration
- `.cloudopsworks/gitversion_githubflow.yaml` — GitHub Flow reference configuration
- `.github/workflows/` — reusable CI/CD orchestration

---

## Artifact packaging

The default `zipGlobs` (files to package) and `excludeGlobs` (files to leave out)
have moved to [`cloudopsworks/blueprints/artifacts/config/xcode.yaml`](https://github.com/cloudopsworks/blueprints/blob/v5.10/artifacts/config/xcode.yaml).
Remove both keys from `.cloudopsworks/cloudopsworks-ci.yaml`. To add project-specific
patterns, set either key as a top-level list in `.cloudopsworks/vars/inputs-global.yaml`.
Each list is merged with its blueprint defaults; omit both to use the defaults unchanged.

## Recommended bootstrap flow

### 1. Create a repository from this template
Create a new repository from `cloudopsworks/xcode-app-template`, then clone it locally.

### 2. Rename the Xcode project
Rename the example project and all related targets to match your application name:

- Rename `I am Groot.xcodeproj` → `<YourApp>.xcodeproj`
- Rename the main app folder and UITests folder to match
- Update `CFBundleIdentifier` in project settings
- Update the Apple Developer Team ID and product bundle in `.cloudopsworks/vars/inputs-global.yaml`

### 3. Bootstrap the version metadata
Install Tronador CLI v0.5.0 or newer and GitHub CLI, and authenticate `gh`
(`gh auth status` must succeed) before using repository-owner-aware project
initialization. Any `tronador project init` invocation requires explicit network
permission with `--allow-network`.

```bash
tronador project version
```
Writes the computed version to `VERSION` using GitVersion semantics.

### 4. Set the base application metadata
Update `.cloudopsworks/vars/inputs-global.yaml`:
- `organization_name`, `organization_unit`, `environment_name`, `repository_owner`
- `xcode.version` — Xcode version to build with (default: `16.4`)
- `xcode.dev_team` — Apple Developer Team ID
- `xcode.product_bundle` — product bundle identifier matching the Xcode project
- `xcode.schemes` — list of Xcode schemes to build
- `xcode.sdks` — target SDKs (e.g., `iphoneos`)
- `xcode.destinations` — build destinations (e.g., `generic/platform=iOS`)
- `xcode.export_options` — code signing and distribution export options
- `cloud` — `aws` or `gcp` for device testing
- `cloud_type` — `device-farm` (AWS) or `firebase-test-lab` (GCP)

### 5. Choose a branching model
```bash
# For GitFlow (develop, feature/*, release/*, hotfix/*)
cp .cloudopsworks/gitversion_gitflow.yaml .cloudopsworks/gitversion.yaml

# For GitHub Flow (main/master, short-lived feature branches)
cp .cloudopsworks/gitversion_githubflow.yaml .cloudopsworks/gitversion.yaml
```

### 6. Configure per-environment inputs
Fill in `.cloudopsworks/vars/inputs-XCODE-ENV.yaml` for each environment:
- `environment` — target environment label (`dev`, `uat`, `prod`, `demo`)
- `xcode.configuration` — `Debug` or `Release`
- Uncomment and fill the `aws` or `gcp` block for the device testing target

---

## Deployment targets

**Azure and DigitalOcean are not supported for mobile device testing.** CloudOps
Works runs device tests on AWS Device Farm or GCP Firebase Test Lab. This does
not affect local tests, signing, or binary publication. Keep `disable_deploy: true`
in environments that only build the binary. Azure and DigitalOcean mobile previews are also
unsupported; keep `preview.enabled: false` for those clouds.

### AWS Device Farm
Use the `aws` block in `inputs-XCODE-ENV.yaml`.

Key fields:
- `aws.region` — must be `us-west-2`
- `aws.device_farm_name` — Device Farm project name
- `aws.device_farm_pool` — device pool (or specify `aws.device` individually)
- `aws.test_script_path` — path to test artifacts (e.g., `device_tests`)
- `aws.test_script_type` — test type (e.g., `XCTEST_UI_TEST_PACKAGE`)

To discover available iOS devices:
```bash
aws devicefarm list-devices --region us-west-2 \
  --filters attribute=PLATFORM,operator=EQUALS,values=IOS \
  --query 'devices[].[model,formFactor,os]' --output table
```

### GCP Firebase Test Lab
Use the `gcp` block in `inputs-XCODE-ENV.yaml`.

Key fields:
- `gcp.project_id` — GCP project ID
- `gcp.region` — GCP region
- `gcp.devices` — list of `model_id`, `version_id`, `locale_id`, `orientation`
- `gcp.test_lab_bucket` — GCS bucket for test results
- `gcp.test_script_type` — `robo`, `xctest`, or `game-loop`

To discover available iOS device models:
```bash
gcloud firebase test ios models list
```

### Azure build settings (not a device-testing target)
Use the `azure` block in `inputs-XCODE-ENV.yaml` for Azure Key Vault secret injection alongside the build.

Key fields:
- `azure.resource_group` — Azure resource group
- `azure.keyvault_name` — Azure Key Vault name
- `azure.keyvault_secret_filter` — secret name prefix to import

---

## GitHub Actions workflow model

For GCP, configure the GitHub Actions secret `DEPLOY_GCP_CREDENTIALS` for
deployment, environment destroy, and unlock. Preview creation and cleanup
instead read `PREVIEW_GCP_CREDENTIALS`. The workflows pass the appropriate
secret as `gcp_credentials`; Blueprint supplies `GOOGLE_CREDENTIALS` to
Terraform/OpenTofu where needed. Neither is a separate GitHub secret.

Key workflows in this template:

- `main-build.yml` — full Xcode build, IPA signing, artifact upload, GitVersion tagging
- `pr-build.yml` — PR validation: build, optional linting, security scan
- `deploy.yml` — dispatched per environment; builds IPA and runs device tests
- `scan.yml` — periodic security and dependency scanning
- `automerge.yml` — auto-merge approved dependency-update PRs
- `pr-close.yaml` — preview environment cleanup when a PR closes
- `jira-integration.yml` — Jira ticket transitions on release events
- `environment-destroy.yml` / `environment-unlock.yml` — environment lifecycle operations

---

## Minimum checklist before first release

- [ ] Xcode project, schemes, and targets are renamed from the example app
- [ ] Apple Developer Team ID and bundle identifier are set in `inputs-global.yaml`
- [ ] Code signing export options are configured for distribution
- [ ] Choose a GitVersion preset and copy it to `.cloudopsworks/gitversion.yaml`
- [ ] Replace all placeholders in `inputs-global.yaml` (`ORG_NAME`, `ORG_UNIT`, `ENV_NAME`, `REPO_OWNER`)
- [ ] Set real `cloud` and `cloud_type` values
- [ ] Fill in `inputs-XCODE-ENV.yaml` with real environment, device, and cloud values
- [ ] Remove `disable_deploy` or set it correctly per environment
- [ ] Configure GitHub environment secrets for each deployment environment
- [ ] Update `README.md` to describe the actual iOS application
- [ ] CI passes on a pull request

---

## Notes

- `.omx/`, `.claude/`, `.opencode/`, and similar agent/tooling directories are intentionally ignored and are not part of the application template contract.
- The template is designed for CloudOps Works blueprint-backed automation; if you remove that integration, also prune the related workflows and `.cloudopsworks/` configuration.
- `runner_set` defaults to `macos-latest`; override per environment in `inputs-XCODE-ENV.yaml` when using self-hosted macOS runners.

---

## Upgrading from the Template

Repositories derived from this template stay in sync with upstream releases using the
`tronador repos` command set. An agent asked to "upgrade", "update from template",
"sync with template", "apply template changes", or "bump template version" should use
these commands — never fetch or apply template changes manually.

### Available upgrade commands

| Command | When to use |
|---|---|
| `tronador repos upgrade` | **Default — patch upgrade.** Pulls the latest patch within the **same minor version**. No breaking changes. Use for routine maintenance. |
| `tronador repos upgrade major` | Pulls the latest release within the **same major version**. May include workflow-level changes. |
| `tronador repos upgrade master` | Pulls from the template's `master` branch tip. Use only when explicitly asked to track the latest unreleased template state. |
| `tronador repos upgrade develop` | Pulls from the template's `develop` branch. Use only for pre-release or preview upgrades. |
| `tronador repos available` | Lists the latest available patch and major versions without modifying anything. Run this first to see what is available. |

### Upgrade workflow for agents

1. Run `tronador repos available` to see the current and latest available versions.
2. Choose the appropriate command (default: `tronador repos upgrade` for a routine patch upgrade).
3. Review the diff — the upgrade overwrites `.github/workflows/` and selected `.cloudopsworks/` metadata; application source files are never touched.
4. Commit the result with: `chore: upgrade from <template-name> <old-version> → <new-version> +semver: patch`
5. Use `/cw-release` to create and merge the hotfix PR (see [Release Workflow — use `cw-release`](#release-workflow--use-cw-release)).

> **Note:** `Makefile`, `.github/`, `.cloudopsworks/labeler.yml`,
> and `.cloudopsworks/LICENSE` are owned by the template and will be overwritten on every upgrade.
> Do not edit these files manually in derived repositories.

---

## AI-assisted upgrade of `.cloudopsworks/vars` configuration files

This section is a machine-readable protocol for AI agents performing a seamless, non-destructive upgrade of all configuration files under `.cloudopsworks/vars/` when a new template version is released. Follow the steps below in order.

### Upgrade overview

The template version locked into this repository is recorded in `.cloudopsworks/_VERSION`. The canonical upstream source is the GitHub repository `cloudopsworks/xcode-app-template`, pinned to the tag that matches the content of `_VERSION`.

An upgrade merges new keys, updated comments, and structural changes from the upstream template into local files **without overwriting values the operator has already set**.

---

### Step 1 — determine current and target versions

1. Read `.cloudopsworks/_VERSION` to get the **current locked version** (e.g., `v1.4.15`).
2. The **target version** is either supplied by the operator or is the latest release tag on `cloudopsworks/xcode-app-template`.
3. Fetch any upstream file from GitHub using the pattern:
   ```
   https://raw.githubusercontent.com/cloudopsworks/xcode-app-template/<version>/<path>
   ```
   Example:
   ```
   https://raw.githubusercontent.com/cloudopsworks/xcode-app-template/v1.4.15/.cloudopsworks/vars/inputs-global.yaml
   ```

---

### Step 2 — identify the deployment type for each environment file

Each `inputs-<name>.yaml` file under `.cloudopsworks/vars/` maps to a specific upstream template. Determine the type using the following priority order:

**Priority 1 — `Agents:` header comment**

If the file contains an `# Agents:` line in its header block, read `cloud` and `cloud_type` directly from it:

```yaml
# Agents: cloud=aws ; cloud_type=device-farm
```

**Priority 2 — fallback to `inputs-global.yaml`**

If no `# Agents:` line is present, read the active `cloud` and `cloud_type` values from `.cloudopsworks/vars/inputs-global.yaml` and apply the mapping table below.

**`cloud` / `cloud_type` → upstream template file:**

| `cloud`             | `cloud_type`      | Upstream template file      |
|---------------------|-------------------|-----------------------------|
| `aws`               | `device-farm`     | `inputs-XCODE-ENV.yaml`     |
| `gcp`               | `firebase-test-lab` | `inputs-XCODE-ENV.yaml`   |

`inputs-global.yaml` always maps to the upstream `inputs-global.yaml` regardless of cloud type.

---

### Step 3 — upgrade deployment target files

The deployment target files identified by the Step 2 mapping table — such as `inputs-KUBERNETES-ENV.yaml`, `inputs-LAMBDA-ENV.yaml`, `inputs-BEANSTALK-ENV.yaml`, `inputs-APPENGINE.yaml`, `inputs-CLOUDRUN.yaml`, `inputs-LIB-ENV.yaml`, and mobile equivalents such as `inputs-ANDROID-ENV.yaml` and `inputs-XCODE-ENV.yaml` — are **scaffolding templates**. They provide placeholder structures and documented examples, not finalized operator configuration.

**Do not merge these files. Overwrite them.**

Upgrade procedure for each deployment target file:

1. **Before overwriting** — inspect the local file and record any operator-configured values (keys that have been uncommented and set to non-placeholder values).
2. **Replace the file** — overwrite the local file entirely with the upstream template version.
3. **Re-apply operator values** — after overwriting, set each previously recorded operator-configured value at its corresponding key in the new file.
4. **Copy in absent files** — if a deployment target file is present in the upstream template but absent locally, copy it in from the upstream template as a new file.

---

### Step 4 — merge `inputs-global.yaml`

`inputs-global.yaml` requires special handling because it contains mandatory operator identity fields alongside a large body of optional commented-out sections.

Merge procedure:

1. **Retain the four mandatory identity fields** verbatim at the top of the file:
   ```yaml
   organization_name: "..."
   organization_unit: "..."
   environment_name: "..."
   repository_owner: "..."
   ```
2. **Retain `cloud` and `cloud_type`** exactly as the operator set them.
3. **For every optional commented-out section** in the upstream template, check the local file:
   - If the operator **has uncommented and configured it** — keep the operator's values; update only surrounding comment text if it changed upstream.
   - If the section **is still fully commented out locally** — replace the entire commented block with the upstream version, capturing any new fields or updated documentation within it.
4. **Append new optional sections** that appear in the upstream template but are entirely absent locally, in fully commented-out form, preserving their upstream position and comments.

---

### Step 5 — upgrade subdirectory files

Apply the merge rules from Step 4 to every file in the following subdirectories, matching each local file to its corresponding upstream file at the same relative path:

- `.cloudopsworks/vars/preview/inputs.yaml`
- `.cloudopsworks/vars/preview/values.yaml`

---

### Step 6 — verify the protected `_VERSION` marker

Do not write `.cloudopsworks/_VERSION` during a manual downstream merge. It is a protected template-generation marker and may change only through the repository's verified, authorized template-upgrade owner (for example `tronador repos upgrade`). After all merges are verified, confirm the authorized upgrade recorded the expected template version; otherwise leave the marker unchanged and report the mismatch.

---

### Upgrade invariants

An agent performing this upgrade must **never**:

- Overwrite a field the operator has explicitly set to a non-placeholder value.
- Remove a commented-out operator value without first reporting it.
- Change the YAML structure of any active (uncommented) operator section.
- Alter a file's opening description comment (`# This file contains...`) unless the upstream version changed it.
- Modify `.cloudopsworks/cloudopsworks-ci.yaml`, `gitversion_*.yaml`, or any file under `.github/workflows/` as part of a vars upgrade — those follow their own upgrade path.
- Hand-edit or stage `_VERSION`; only the verified, authorized template-upgrade owner may change it after the file merges are complete.

---

### Conflict resolution

When a merge cannot be resolved automatically (for example, the upstream template restructured a section that the operator has customized):

1. Emit a diff showing both the upstream template block and the local operator block side by side.
2. Pause and present the conflict to the operator, asking which version to keep or whether a manual merge is needed.
3. Never silently choose one side.

---

## Release Workflow — use `cw-release`

Use `cw-release` for normal releases. Do not create release branches, hotfix
branches, tags, or release PRs by hand outside the source-only exception below.

### Canonical template-source releases

This applies only when both origin URLs and GitHub's template metadata identify
`cloudopsworks/xcode-app-template`, its default branch is `master`, and
`.cloudopsworks/gitversion.yaml` is absent from the checkout, index, and
primary branch. Use a feature branch from the exact remote `master` commit and
calculate versions with GitVersion defaults. Do not install a preset just to
release this source.

For an explicitly authorized patch without Tronador, use Git, GitVersion and
GitHub. Establish the expected patch from the last stable GitHub release and
its tag. Verify that GitVersion's `MajorMinorPatch` agrees on both the feature
branch and a simulated conventional merge to `master` before updating
`.cloudopsworks/_VERSION` in the PR. Record the version bump separately. Recheck
the calculation against the actual merge before tagging; do not publish if it
differs from the expected patch.

Merge the tested PR at its checked head and never push directly to `master`.
Publish the annotated tag and GitHub release only if repository-level Actions
are disabled, no effective rules require checks, and no CI publisher owns the
release. Recheck ownership and tag/merge parity before publication. If ownership
changes, defer to the configured release owner.

Generated applications and forks do not use this exception. Select their
GitVersion preset and leave their workflow behavior and template-upgrade
marker unchanged.

### When to invoke `cw-release`

Use it whenever you are asked to:
- Release, ship, or publish a new version (patch, minor, or major)
- Create a hotfix or patch release
- Create a release branch or feature-merge PR
- Tag and publish a version

### How to run it

In Claude Code (CLI, IDE extension, or web):

```
/cw-release
```

### What the skill does

1. Verifies the active GitVersion flow or the canonical template-source exception above.
2. Reads the repo-local release policy from `.cloudopsworks/cloudopsworks-ci.yaml`.
3. Drives the shared `tronador` CLI / `gh` release path end-to-end.
4. Creates the correct branch, PR, tag, and GitHub Release in the right sequence.

> Outside the canonical source-only exception, let `cw-release` orchestrate tags and GitHub releases.
