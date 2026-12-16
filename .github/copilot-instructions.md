# Trunk Code Quality Plugin

This repository is a shared [Trunk](https://docs.trunk.io/) plugin for the 3ware organisation. Consuming repositories source it from their `.trunk/trunk.yaml` to get a common set of linters, custom linter definitions, exported configs, actions and tools. Changes affect every consumer on their next Trunk upgrade, so keep changes compatible, deliberate and documented.

## Tech stack

- Trunk Code Quality plugin format (`version: 0.1`), extending the upstream [trunk-io/plugins](https://github.com/trunk-io/plugins).
- [plugin.yaml](../plugin.yaml) as the root plugin definition: runtimes, enabled and disabled linters, custom definitions, exported configs, ignores, actions and tools.
- Per-linter plugin definitions under `linters/<name>/plugin.yaml`, each with a `README.md`.
- Shared linter configs in `configs/`, exported to consumers via `exported_configs`.
- Bash scripts in `scripts/`, run by Trunk actions via `${plugin}/scripts/...`.
- GitHub Actions workflows for this repository's own CI, with `gh actions-lock` managing the actions lockfile.
- release-please (`simple` release type) for versioning and changelog generation, and Renovate for dependency updates.

## Guidelines

- Treat a change as breaking when consumers must change their repository to remain compatible or may start failing checks. Examples include enabling a new linter, tightening a shared config, raising `required_trunk_version`, removing a linter, definition or exported config, or renaming a custom action. Breaking changes need a major version bump and must not be approved automatically.
- Keep `lint.enabled` entries pinned to explicit versions (`name@version`) and in alphabetical order. Custom `definitions` must match an enabled linter, and `known_good_version` in `linters/*/plugin.yaml` should track the pinned version.
- Add a comment to `plugin.yaml` and linter definitions explaining why a non-default setting, override or disabled linter exists.
- Every file in `configs/` that consumers should receive must be listed in `exported_configs` in `plugin.yaml`. Consumers can override an exported config by adding a file with the same name, so keep the defaults strict but sensible.
- Keep each linter override in `linters/<name>/plugin.yaml` minimal, and document the reason and any removal condition in its `README.md`.
- Scripts in `scripts/` must be Bash with `set -euo pipefail`, pass `shellcheck` and `shfmt`, and exit early when there is nothing to check. Make them executable and reference them from `plugin.yaml` actions using `${plugin}/scripts/<name>.sh`.
- Pin GitHub Actions used in this repository's workflows to explicit versions, keep permissions minimal and declared explicitly, and keep `.github/workflows/actions.lock` up to date with `gh actions-lock`. Keep `.github/gh-actions-lock.version` aligned with the version used by `scripts/actions-lock-verify.sh`.
- Keep `.github/README.md` and the per-linter READMEs aligned with `plugin.yaml` whenever linters, definitions, configs or actions change.
- Use conventional pull request titles with a required scope (`actions`, `config`, `deps`, `plugin`, `release`, `renovate`, `security`, `trunk`). They become the squashed commit message and drive release-please release notes and version bumps.
- Follow `.editorconfig` and keep changes focused on the requested linter, config or script.
- Use British English spelling and grammar.

### Code Ownership

- CODEOWNERS assigns `@3ware/repo-maintainers` by default, with explicit exceptions for paths without a designated owner.
- Keep the paths without a designated code owner in CODEOWNERS and the PR Check `path-filters` list in sync.

### Linting and Formatting

- Run `trunk check` to validate changes. Use `trunk fmt` to apply configured formatting when needed. The trunk executable is at `.trunk/tools/trunk` if it is not on `PATH`.
- Keep repo-specific linter configs in `.trunk/configs/`, rather than the repository root.
- For linters shared by Trunk and CodeRabbit, keep CodeRabbit’s tool disabled where Trunk owns the corresponding check.

## Project structure

- `plugin.yaml`: root plugin definition consumed by other repositories.
- `linters/<name>/plugin.yaml` and `linters/<name>/README.md`: custom or overridden linter definitions (`actionlint`, `jsonvet`) and their documentation.
- `configs/`: shared linter configs exported to consumers (`.markdownlint.yaml`, `.shellcheckrc`, `.yamllint.yaml`, `zizmor.yaml`).
- `scripts/`: scripts invoked by Trunk actions (for example `actions-lock-verify.sh`).
- `.trunk/trunk.yaml`: this repository's own Trunk config, which sources the plugin locally with `local: .`.
- `.github/workflows/`: this repository's automation (lint, PR title check, release, scheduled and Trunk upgrade workflows), plus `actions.lock`.
- `.github/README.md`: consumer-facing documentation of the plugin's linters, definitions, configs and actions.
- `.github/release-please-config.json`, `.github/release-please-manifest.json`, `.github/renovate.json`, and `CHANGELOG.md`: release and dependency configuration and history.
- `.github/gh-actions-lock.version`: pinned `gh actions-lock` version.

## Resources

- The [Trunk plugin documentation](https://docs.trunk.io/code-quality/overview/getting-started/configuration/plugins/external-repositories) covers external plugin repositories, and [trunk-io/plugins](https://github.com/trunk-io/plugins) is the reference for linter definitions.
- Use `.github/README.md` as the source for how consumers use this plugin.
- `trunk check` and `trunk fmt` lint and format changed files; run them before committing.
- `trunk upgrade` and `trunk-upgrade.yaml` update pinned tool versions; update `plugin.yaml`, `known_good_version` and docs together.
- Use `gh actions-lock` to update the actions lockfile when workflow action references change.
