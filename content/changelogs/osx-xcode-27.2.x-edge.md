---
title: Xcode 27.2 with edge updates changelog
summary: Changelog of stack updates
type: basic_page
---

## Updates

### Stack update `v2026-12-16` (released 2026-12-17)

- macOS update `27.0.1 (26A434)` → `27.3 (26C62)`
- OpenSSH upgrade: `10.3p1` → `10.6p1`
- Homebrew package upgrades

### Stack update `v2026-12-10` (released 2026-12-14)

- Homebrew package upgrades

### Stack update `v2026-12-08`

- [GNU version of tar](https://formulae.brew.sh/formula/gnu-tar) is now preinstalled and available in `$PATH` as `gtar`.
- Sentry CLI upgrade: `3.8.2` -> `4.7.0`, now invoked as `sentry` instead of `sentry-cli`. See [Sentry CLI migration notes](https://cli.sentry.dev/migrating-from-v3/) for details.
- Homebrew package upgrades

### Stack update `v2026-11-16` (released 2026-11-17)

- Homebrew package upgrades

### Stack update `v2026-11-04`

- [Xcode 27.2](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_2-release-notes) (build `27B52`)
- Following [Apple's workaround](https://support.apple.com/en-us/149555), we untrust the [compromised eMudhra intermediate CAs](https://bitrise.io/blog/post/emudhra-certificate-compromise-bitrise) in the macOS system trust store (`/etc/ssl/cert.pem`), used by the system `curl` (`/usr/bin/curl`), `git` and other built-in tools
- Homebrew package upgrades

### Stack update `v2026-10-21` (released 2026-10-21)

- macOS update `26.6.1 (25G76)` → `27.0.1 (26A434)`
- Next to [Apple's immediate certificate revocations](https://support.apple.com/en-us/149555), we untrust the [compromised eMudhra intermediate CAs](https://emudhra.we-have-a-problem.com/) in Homebrew's trust store:
  - Homebrew `ca-certificates` upgrade: `2026-09-25` -> `2026-10-20`
  - `curl` itself didn't need an update: it uses the certificates from Homebrew's `ca-certificates`, so it rejects the compromised CAs now
  - The same applies to OpenSSL and other tools that use Homebrew's OpenSSL trust store
- AWS CLI upgrade: `2.38.1` → `2.38.3`
- GitHub CLI upgrade: `2.102.0` → `2.102.1`
- Google Cloud CLI upgrade: `587.0.0` → `590.0.0`
- Bitrise guest agent upgrade: `2.10.1` → `2.10.7`
- Crowdin CLI upgrade: `5.4.0` → `5.5.0`
- pre-commit upgrade: `4.6.2` → `4.7.0`
- uv upgrade: `0.12.21` → `0.13.4`
- Homebrew package upgrades

### Stack update `v2026-10-20` (released 2026-10-20)

- [Xcode 27.2 RC](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_2-release-notes) (build `27B48`) on macOS 26.6.1 (25G76)
- Homebrew package upgrades

### Stack update `v2026-10-15` (released 2026-10-15)

- [Xcode 27.2 Beta 3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_2-release-notes) (build `27B5038j`) on macOS 26.6.1 (25G76)
- There is a new iOS 27.2 simulator runtime for iPhone Duo (build `24B91011`) alongside the general-purpose iPhone simulator runtime for iOS 27.2 (build `24B5110a`). The `Bitrise iOS default` for iOS 27.2 remains the general-purpose simulator.
- Bitrise CLI upgrade: `3.1.0` → `3.2.1`
- AWS CLI upgrade: `2.37.9` → `2.38.1`
- Firebase CLI upgrade: `15.32.1` → `15.33.0`
- 1Password CLI upgrade: `2.40.0` → `2.41.0`
- OpenVPN upgrade: `2.7.7` → `2.7.8`
- Fastlane upgrade: `2.240.1` → `2.241.0`
- Kotlin upgrade: `2.4.20` → `2.4.21`
- Homebrew package upgrades

### Stack update `v2026-10-06`

- Fixed: `xcodebuild` no longer hangs on a keychain prompt or fails with `-25308` when it resolves private Swift package repos over HTTPS. Homebrew's git now stores credentials through Apple's `git-credential-osxkeychain`, so Xcode's `git` can read them.
- Homebrew package upgrades

### Stack update `v2026-10-02` (released 2026-10-05)

- Android SDK: Emulator upgraded to `37.2.12`
- Bitrise CLI upgrade: `3.0.0` → `3.1.0`
- Git upgrade: `2.55.0` → `2.56.0`
- GitHub CLI upgrade: `2.101.0` → `2.102.0`
- AWS CLI upgrade: `2.37.5` → `2.37.7`
- Google Cloud CLI upgrade: `582.0.0` → `587.0.0`
- Firebase CLI upgrade: `15.31.0` → `15.32.1`
- yq upgrade: `4.53.6` → `4.54.1`
- LicensePlist upgrade: `3.28.2` → `3.28.3`
- Homebrew package upgrades

### Stack update `v2026-09-29` (released 2026-09-29)

- [Xcode 27.2 Beta 2](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_2-release-notes) (build `27B5028f`) on macOS 26.6.1 (25G76)
- `applesimutils` removed: its Homebrew tap is no longer maintained and doesn't work with recent Homebrew versions. Use `xcrun simctl` instead.
- Homebrew package upgrades

### Stack update `v2026-09-18`

- AWS CLI upgraded: `2.36.47` → `2.36.48`
- Homebrew package upgrades

### Stack update `v2026-09-17`

Initial stack release with [Xcode 27.2 Beta 1](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_2-release-notes) (build `27B5019j`) on macOS 26.6.1 (25G76)
