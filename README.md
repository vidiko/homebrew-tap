<!--
SPDX-FileCopyrightText: 2026 Lusoris <lusoris@pm.me>
SPDX-License-Identifier: EUPL-1.2
-->
<!-- markdownlint-disable MD013 MD033 MD041 -->

# Vidiko Homebrew tap

This [Homebrew](https://brew.sh/) tap packages [VMAFx](https://github.com/vidiko/vmafx), a toolkit for measuring perceptual video quality.

[![Verification gate](https://img.shields.io/github/actions/workflow/status/vidiko/homebrew-tap/ci.yml?branch=main&event=push&style=for-the-badge&labelColor=111a35&label=Verification%20gate)](https://github.com/vidiko/homebrew-tap/actions/workflows/ci.yml)
[![REUSE](https://img.shields.io/github/actions/workflow/status/vidiko/homebrew-tap/reuse.yml?branch=main&event=push&style=for-the-badge&labelColor=111a35&label=REUSE)](https://github.com/vidiko/homebrew-tap/actions/workflows/reuse.yml)
[![Docs](https://img.shields.io/github/actions/workflow/status/vidiko/homebrew-tap/pages.yml?branch=main&event=push&style=for-the-badge&labelColor=111a35&label=Docs)](https://github.com/vidiko/homebrew-tap/actions/workflows/pages.yml)

<img src="docs/assets/homebrew-tap-readme-banner.svg" alt="homebrew-tap: Homebrew formulae for VMAFx" height="120" />

## Install VMAFx

Check the [formula directory](https://github.com/vidiko/homebrew-tap/tree/main/Formula) for `vmafx.rb`. If it is missing, use the [VMAFx release downloads](https://github.com/vidiko/vmafx/releases/latest). A release can be available there before its formula reaches the tap.

Once the formula is listed, run the following commands.

```sh
brew tap vidiko/tap
brew install vidiko/tap/vmafx
vmafx --version
```

Use `vmafx` to run the toolkit. The [formula generator](https://github.com/vidiko/vmafx/blob/master/scripts/release/distribution.py) keeps the library and headers separate so the installation can coexist with the `libvmaf` that FFmpeg uses.

## How releases reach the tap

The VMAFx release job turns its [distribution manifest](https://github.com/vidiko/vmafx/blob/master/packaging/manifest.toml) into a formula and opens a pull request here. The version becomes available through Homebrew when the checks pass and the pull request merges. Release candidates stay out of the tap.

- [Installation guide](https://vidiko.github.io/homebrew-tap/)
- [How the publisher works](https://github.com/vidiko/vmafx/blob/master/docs/adr/3387-homebrew-tap-publish.md)
- [Project decisions](docs/adr/README.md)
- [Contribute or verify changes](CONTRIBUTING.md). Use `git commit -S -s` to sign each commit and add the `Signed-off-by` trailer that CI checks.

A [tap](https://docs.brew.sh/Taps) is a Git repository of Homebrew packages. The name comes from beer brewing. Homebrew drops the `homebrew-` prefix from `vidiko/homebrew-tap`, giving the short name `vidiko/tap`. Pronounce it **HOME-brew tap**.

## 💖 Support

- **Security vulnerabilities**: report privately under [SECURITY.md](SECURITY.md).
- **Questions and bugs**: open an issue on [GitHub Issues](https://github.com/vidiko/homebrew-tap/issues).
- **Sponsorship**: support the project through [GitHub Sponsors](https://github.com/sponsors/lusoris) or [Ko-fi](https://ko-fi.com/lusoris).

[![Security policy](https://img.shields.io/badge/Security-Policy-3b82f6?style=for-the-badge&labelColor=111a35)](SECURITY.md)
[![HISS-21](https://img.shields.io/badge/Standards-HISS--21-06b6d4?style=for-the-badge&logo=nasa&labelColor=111a35)](AGENTS.md)
[![Conventional Commits](https://img.shields.io/badge/Commits-Conventional-8b5cf6?style=for-the-badge&logo=conventionalcommits&logoColor=white&labelColor=111a35)](CONTRIBUTING.md)
[![License](https://img.shields.io/badge/License-EUPL--1.2-3b82f6?style=for-the-badge&labelColor=111a35)](LICENSE)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-8b5cf6?style=for-the-badge&logo=githubsponsors&logoColor=white&labelColor=111a35)](https://github.com/sponsors/lusoris)
[![Ko-fi](https://img.shields.io/badge/Support-Ko--fi-8b5cf6?style=for-the-badge&logo=kofi&logoColor=white&labelColor=111a35)](https://ko-fi.com/lusoris)

## Upstream and licence

[Homebrew](https://brew.sh) supplies the tap mechanism; no Homebrew code is
vendored here ([Formula/](Formula/)). The documentation site configuration is
adapted from the Praetor MkDocs preset ([mkdocs.yml](mkdocs.yml)).

homebrew-tap is licensed under the European Union Public Licence 1.2
([LICENSE](LICENSE)), the licence of VMAFx's own code. Licence and copyright
information for every file follows the [REUSE](https://reuse.software)
specification ([REUSE.toml](REUSE.toml), [LICENSES/](LICENSES/)).

## Standards & Governance

This repository declares the High-Integrity Systems Standard (HISS-21) in
[AGENTS.md](AGENTS.md). The `make verify-all` target defined in
[Makefile](Makefile) is the repository gate.

<!-- praetor:readme-governance:start -->
Praetor manages this repository's declared governance policy. This managed
block records adoption state; it is not a verification certificate.

**Verification**: `make verify-all` runs the repository's configured
verification cascade.

**HISS Audit**: `praetorctl audit` enforces policy, generated-surface
integrity, and the debt ratchet.

**Context Sync**: `praetorctl compile-context --verify` verifies every
generated agent context against `AGENTS.md`.

**Debt Baseline**: `.standards-baseline.json` anchors the debt ratchet at
0 recorded infractions; audit forbids growth.
<!-- praetor:readme-governance:end -->
