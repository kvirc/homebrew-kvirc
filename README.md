# KVIrc Homebrew tap

Homebrew tap for [KVIrc](https://www.kvirc.net/), the Qt-based IRC client, for macOS and Linux.

The `kvirc` cask in homebrew/cask was disabled on 2026-09-01 because the release
DMG isn't signed and notarized, so it fails Homebrew's Gatekeeper check
([kvirc/KVIrc#2767](https://github.com/kvirc/KVIrc/issues/2767)). This tap ships
a formula instead. Homebrew doesn't quarantine formulae or their bottles, so
macOS opens KVIrc without a Gatekeeper prompt.

## Install

```sh
brew install kvirc/kvirc/kvirc
```

For the current development version (built from master):

```sh
brew install --HEAD kvirc/kvirc/kvirc
```

On macOS, to launch KVIrc from Finder, Launchpad or Spotlight, link the app into /Applications:

```sh
ln -sf "$(brew --prefix)/opt/kvirc/KVIrc.app" /Applications/KVIrc.app
```

`kvirc` is also available on your PATH.

## Upgrading

```sh
brew upgrade kvirc
```

## Maintaining

- `.github/workflows/tests.yml` runs `brew test-bot` on pull requests and builds
  bottles on macOS (Apple Silicon) and Linux runners.
- After a pull request passes CI, run the **brew pr-pull** workflow from the
  Actions tab with the pull request number. It uploads the bottles as release
  assets and pushes the bottle commit to master.
- `.github/workflows/autobump.yml` opens a pull request when a new KVIrc release tag appears.
- To release a new version by hand, update `tag:` and `revision:` in `Formula/kvirc.rb`.
