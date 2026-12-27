# Vicinae (Mambattu fork)

A fork of [vicinaehq/vicinae](https://github.com/vicinaehq/vicinae) that follows upstream releases with a few commits carried on top. Everything not listed here is upstream Vicinae, unchanged: see the [upstream README](https://github.com/vicinaehq/vicinae#readme) and [docs](https://docs.vicinae.com).

## What this fork carries

- **Own release channel.** The in-app updater checks [Mambattu/vicinae releases](https://github.com/Mambattu/vicinae/releases), never upstream's. macOS builds are signed and notarized with the Mambattu LLC Developer ID (team `XTED42S9SG`).
- **TLS 1.3 on macOS.** The app bundles OpenSSL 3 so Qt can negotiate TLS 1.3, falling back to SecureTransport if it fails to load. Proposed upstream as [vicinaehq/vicinae#2399](https://github.com/vicinaehq/vicinae/pull/2399).
- **macOS build fixes** for Qt 6.12 and Xcode paths with spaces, proposed upstream as [vicinaehq/vicinae#2400](https://github.com/vicinaehq/vicinae/pull/2400).

A carried commit with an `Upstream-PR:` trailer stops being carried once that PR ships in an upstream release.
- The `fork-*` workflows and this file.

`git log --first-parent --no-merges <upstream tag>..main` lists exactly the carried commits.

### Install

macOS (Apple silicon, Sonoma or later) via Homebrew:

```sh
brew install --cask mambattu/tap/vicinae-mambattu
```

Or download `Vicinae.dmg` from the [releases page](https://github.com/Mambattu/vicinae/releases). It replaces an upstream install: remove the `vicinae` cask first.

Switching from the upstream build changes the signing team (`GAKKWN484D` to `XTED42S9SG`) under the same bundle id, so macOS asks again for Accessibility, Calendars, Contacts, Microphone and Automation, and for access to keychain items the upstream build created. Remove the old Vicinae entries in System Settings › Privacy & Security if they linger.

## Staying in sync

```mermaid
flowchart LR
  up[upstream release vX.Y.Z] --> sync[fork-sync: carry main onto vX.Y.Z]
  sync -- conflict --> issue[issue, releases paused]
  sync --> pr[PR sync/vX.Y.Z]
  pr -- approve --> land[fork-sync-land: merge to main, tag vX.Y.Z.1]
  land --> draft[fork-release: validate the tag, open a draft]
  draft --> mac[GitLab: build, sign, notarize, upload Vicinae.dmg]
  mac --> pub[fork-release: publish]
  pub --> cask[fork-homebrew-bump: update the cask]
```

[`fork-sync.yml`](workflows/fork-sync.yml) runs hourly. It cherry-picks `main`'s carried commits onto the new upstream tag (dropping patches upstream has shipped) and opens a sync PR. Approving it lands the PR on `main` as a merge, so `main` only moves forward, and tags `v<upstream>.1`. [`fork-release.yml`](workflows/fork-release.yml) validates that tag and opens a draft release. A self-hosted GitLab pipeline on a macOS VM picks up the draft, builds, signs and notarizes `Vicinae.dmg`, uploads it and dispatches fork-release again with the commit it built; fork-release then publishes the draft and bumps the [tap](https://github.com/Mambattu/homebrew-tap). A failed GitHub run is retried once, then opens an issue. A failed GitLab build leaves a `gitlab-build.txt` asset on the draft and is not retried until that asset is deleted. Upstream's own workflows are disabled in this repo.

Fork tags have four parts, `v<upstream>.<n>`, because the fork also holds upstream's tags. To re-release the same base, tag the new `main` commit with the next `n`.

### Secrets

| Secret | Used by | What it is |
|---|---|---|
| `SYNC_TOKEN` | fork-sync, fork-sync-land | Fine-grained token for Mambattu/vicinae only: Contents, Pull requests and Workflows read and write. Pushes sync branches, `main` and tags; a tag pushed with `GITHUB_TOKEN` would not start the release |
| `TAP_TOKEN` | fork-homebrew-bump | Fine-grained token for Mambattu/homebrew-tap only: Contents read and write |

The signing certificate, notarization credentials and a token that uploads to drafts and dispatches fork-release (Contents and Actions read and write on Mambattu/vicinae) live in the GitLab project, not here.

### First release

1. Set the secrets above, and the GitLab pipeline's variables.
2. Disable every workflow that isn't `fork-*` (`gh workflow disable <name>`) before anything is pushed to `main`; fork-sync keeps them disabled afterwards.
3. Tag the `main` commit and push the tag with your own credentials: `git tag -a v0.31.2.1 -m v0.31.2.1 origin/main && git push origin v0.31.2.1`.

fork-sync fails until that release is published, because it takes its base from the latest fork release.

This file lives in `.github/` so GitHub shows it on the repo page while the root `README.md` stays identical to upstream.

## License

GPL-3.0, as upstream. See [LICENSE](../LICENSE).
