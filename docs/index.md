---
description: "Homebrew tap of the Vidiko organisation: formulae for VMAFx."
---

# Vidiko Homebrew tap

This [Homebrew](https://brew.sh/) tap packages [VMAFx](https://github.com/vidiko/vmafx), a toolkit for measuring perceptual video quality.

## Install VMAFx

Check the [formula directory](https://github.com/vidiko/homebrew-tap/tree/main/Formula) for `vmafx.rb`. If it is missing, use the [VMAFx release downloads](https://github.com/vidiko/vmafx/releases/latest). A release can be available there before its formula reaches the tap.

Once the formula is listed, run the following commands.

```sh
brew tap vidiko/tap
brew install vidiko/tap/vmafx
vmafx --version
```

Use `vmafx` to run the toolkit. The [formula generator](https://github.com/vidiko/vmafx/blob/master/scripts/release/distribution.py) keeps the library and headers separate so the installation can coexist with the `libvmaf` that FFmpeg uses.

## How a formula arrives

The VMAFx release job generates the formula and opens a pull request on the
tap. The tap's required checks run before the pull request merges. An
identical formula already in the tap is left alone; release candidates are
not published to the tap
([ADR-3387][adr-3387]).

## The name

A Homebrew *tap* is a Git repository of formulae that `brew tap` adds next to
the core formulae. Homebrew requires the repository name `homebrew-<name>`;
`brew` addresses this one as `Vidiko/tap`
([Homebrew Taps](https://docs.brew.sh/Taps)).

Vidiko is the organisation that succeeds VMAFx; new project repositories are
created under it. *Tap* is Homebrew's own term from its beer-brewing
vocabulary. Pronunciation is **HOME-brew tap** (/ˈhoʊm.bruː tæp/).

## Where to go next

| Page | What it covers |
| :--- | :--- |
| [README](../README.md) | The tap, installation and release process. |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Contribution and verification. |
| [decision records](adr/README.md) | The tap's architectural decisions. |

[adr-3387]: https://github.com/vidiko/vmafx/blob/master/docs/adr/3387-homebrew-tap-publish.md
