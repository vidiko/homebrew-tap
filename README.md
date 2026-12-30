<!--
SPDX-FileCopyrightText: 2026 Lusoris <lusoris@pm.me>
SPDX-License-Identifier: EUPL-1.2
-->
<!-- markdownlint-disable MD013 MD033 MD041 -->

# Vidiko Homebrew tap

Use Homebrew on macOS or Linux to install VMAFx and compare a compressed video with its original.

[![Verification gate](https://img.shields.io/github/actions/workflow/status/vidiko/homebrew-tap/ci.yml?branch=main&event=push&style=for-the-badge&labelColor=111a35&label=Verification%20gate)](https://github.com/vidiko/homebrew-tap/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/github/actions/workflow/status/vidiko/homebrew-tap/pages.yml?branch=main&event=push&style=for-the-badge&labelColor=111a35&label=Docs)](https://github.com/vidiko/homebrew-tap/actions/workflows/pages.yml)
[![License](https://img.shields.io/badge/License-EUPL--1.2-3b82f6?style=for-the-badge&labelColor=111a35)](LICENSE)

<picture>
  <source media="(max-width: 600px)" srcset="docs/assets/readme-phone.png">
  <img src="docs/assets/readme.png" width="100%" alt="homebrew-tap — fresh from the tap. A copper brewing kettle, a cask and a tap.">
</picture>

[Installation guide](https://vidiko.github.io/homebrew-tap/#install-vmafx) · [VMAFx downloads](https://github.com/vidiko/vmafx/releases/latest)

## Install VMAFx

```sh
brew tap vidiko/tap
brew install vidiko/tap/vmafx
vmafx --version
```

The last command prints the installed version. Homebrew builds VMAFx on your machine, so the install takes a few minutes.

To score a clip, put the original after `-r` and the compressed copy after `-d`:

```sh
vmafx -r original.y4m -d compressed.y4m
```

[VMAFx](https://github.com/vidiko/vmafx) compares the clips and prints a score from 0 to 100. A higher score means the compressed copy looks closer to the original.

The formula installs the latest final VMAFx release that has been merged into this tap. It runs on the processor only; for graphics card builds, see the [VMAFx install guide](https://github.com/vidiko/vmafx/blob/master/docs/getting-started/index.md). FFmpeg from Homebrew brings its own `libvmaf`, and both can stay installed side by side.

## How releases reach the tap

Each final VMAFx release opens a pull request here with the new formula. You can install that version once the checks pass and the pull request is merged. Until then, the [VMAFx release page](https://github.com/vidiko/vmafx/releases/latest) has the downloads. Release candidates stay out of the tap.

- [How the publisher works](https://github.com/vidiko/vmafx/blob/master/docs/adr/3387-homebrew-tap-publish.md)
- [Project decisions](docs/adr/README.md)
- [Contribute or verify changes](CONTRIBUTING.md). Use `git commit -S -s` to sign each commit and add the `Signed-off-by` trailer that CI checks.

## 💖 Support

- **Security vulnerabilities**: report privately under [SECURITY.md](SECURITY.md).
- **Questions and bugs**: open an issue on [GitHub Issues](https://github.com/vidiko/homebrew-tap/issues).
- **Sponsorship**: support the project through [GitHub Sponsors](https://github.com/sponsors/lusoris) or [Ko-fi](https://ko-fi.com/lusoris).

[![REUSE](https://img.shields.io/github/actions/workflow/status/vidiko/homebrew-tap/reuse.yml?branch=main&event=push&style=for-the-badge&labelColor=111a35&label=REUSE)](https://github.com/vidiko/homebrew-tap/actions/workflows/reuse.yml)
[![Security policy](https://img.shields.io/badge/Security-Policy-3b82f6?style=for-the-badge&labelColor=111a35)](SECURITY.md)
[![HISS-21](https://img.shields.io/badge/Standards-HISS--21-06b6d4?style=for-the-badge&logo=nasa&labelColor=111a35)](AGENTS.md)
[![Conventional Commits](https://img.shields.io/badge/Commits-Conventional-8b5cf6?style=for-the-badge&logo=conventionalcommits&logoColor=white&labelColor=111a35)](CONTRIBUTING.md)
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

## The name

A [tap](https://docs.brew.sh/Taps) is a Git repository of Homebrew packages; the word comes from beer brewing. Homebrew drops the `homebrew-` prefix from `vidiko/homebrew-tap`, giving the short name `vidiko/tap`. Pronounce it **HOME-brew tap**.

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
