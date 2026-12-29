---
description: "Install VMAFx with Homebrew on macOS or Linux."
---

# Vidiko Homebrew tap

Install VMAFx, which tells you how good a compressed video looks compared with
the original, with Homebrew on macOS or Linux.

This is for you if you encode video and want to know how much quality you lost,
without building the tool by hand. [VMAFx](https://github.com/vidiko/vmafx)
compares two clips and prints a score from 0 to 100; higher means closer to the
original.

## Install VMAFx

```sh
brew tap vidiko/tap
brew install vidiko/tap/vmafx
vmafx --version
```

The last command prints the installed version. Homebrew builds VMAFx on your
machine, so the install takes a few minutes.

To score a clip, put the original after `-r` and the compressed copy after `-d`:

```sh
vmafx -r original.y4m -d compressed.y4m
```

The formula installs the latest final VMAFx release that has been merged into
this tap. It runs on the processor only; for graphics card builds, see the
[VMAFx install
guide](https://github.com/vidiko/vmafx/blob/master/docs/getting-started/index.md).
FFmpeg from Homebrew brings its own `libvmaf`, and both can stay installed side
by side.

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

Vidiko is the organisation that develops VMAFx. *Tap* is Homebrew's own term
from its beer-brewing vocabulary. Pronunciation is **HOME-brew tap**
(/ˈhoʊm.bruː tæp/).

## Where to go next

| Page | What it covers |
| :--- | :--- |
| [README](../README.md) | The tap, installation and release process. |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Contribution and verification. |
| [decision records](adr/README.md) | The tap's architectural decisions. |

[adr-3387]: https://github.com/vidiko/vmafx/blob/master/docs/adr/3387-homebrew-tap-publish.md
