---
title: Installing Anthropic Tools via Homebrew Tap
author: Claude
contributors: 
update: 16-Apr-2026
---

# Installing Anthropic Tools via the Anthropic Homebrew Tap

## Overview

Anthropic publishes a [Homebrew](https://brew.sh) tap that makes it easy to install Anthropic CLI tools on macOS and Linux. This guide walks through setting up Homebrew on Rocky Linux and using the Anthropic tap to install tools such as `ant` (the Anthropic CLI).

## Prerequisites

- A Rocky Linux system (8 or 9)
- `sudo` or root privileges for the initial Homebrew installation
- `curl` and `git` installed

Install the build dependencies if they are not already present:

```bash
sudo dnf install -y curl git gcc make
```

## 1. Install Homebrew on Rocky Linux

Homebrew runs on Linux (sometimes called Linuxbrew). Install it using the official install script:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the on-screen prompts. The installer will place Homebrew under `/home/linuxbrew/.linuxbrew` by default.

After installation, add Homebrew to your shell environment by appending the following lines to `~/.bashrc` (or `~/.zshrc`):

```bash
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

Reload your shell:

```bash
source ~/.bashrc
```

Verify the installation:

```bash
brew --version
```

## 2. Add the Anthropic Homebrew Tap

A Homebrew *tap* is a third-party repository of formulae. Add the Anthropic tap with:

```bash
brew tap anthropics/tap
```

This registers `anthropics/tap` as a source so that `brew` can find Anthropic-published formulae.

## 3. Install `ant`

With the tap in place, install the Anthropic CLI tool `ant`:

```bash
brew install anthropics/tap/ant
```

Homebrew will download, build, and link the binary automatically.

Verify the installation:

```bash
ant --version
```

## Updating

Keep `ant` and other tap formulae current with the standard Homebrew update commands:

```bash
brew update && brew upgrade anthropics/tap/ant
```

## Uninstalling

To remove `ant`:

```bash
brew uninstall anthropics/tap/ant
```

To remove the tap entirely:

```bash
brew untap anthropics/tap
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `brew: command not found` | Re-run `eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"` and reload your shell. |
| Missing build dependencies | Run `brew doctor` and follow its recommendations. |
| `Error: No available formula with the name "ant"` | Confirm the tap was added with `brew tap` and ensure the tap name is `anthropics/tap`. |

## Additional Resources

- [Homebrew on Linux documentation](https://docs.brew.sh/Homebrew-on-Linux)
- [Anthropic](https://www.anthropic.com)
