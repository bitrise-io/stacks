---
title: Xcode 27.0 with edge updates changelog
summary: Changelog of stack updates
type: basic_page
---

## Updates

### Stack update `v2026-12-16` (released 2026-12-17)

- macOS update `27.0.1 (26A434)` → `27.3 (26C62)`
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

- Following [Apple's workaround](https://support.apple.com/en-us/149555), we untrust the [compromised eMudhra intermediate CAs](https://bitrise.io/blog/post/emudhra-certificate-compromise-bitrise) in the macOS system trust store (`/etc/ssl/cert.pem`), used by the system `curl` (`/usr/bin/curl`), `git` and other built-in tools
- Homebrew package upgrades

### Stack update `v2026-10-21`

- macOS update `26.6.1 (25G76)` → `27.0.1 (26A434)`
- Next to [Apple's immediate certificate revocations](https://support.apple.com/en-us/149555), we untrust the [compromised eMudhra intermediate CAs](https://emudhra.we-have-a-problem.com/) in Homebrew's trust store:
  - Homebrew `ca-certificates` upgrade: `2026-09-25` -> `2026-10-20`
  - `curl` itself didn't need an update: it uses the certificates from Homebrew's `ca-certificates`, so it rejects the compromised CAs now
  - The same applies to OpenSSL and other tools that use Homebrew's OpenSSL trust store
- Bitrise guest agent upgrade: `2.10.1` → `2.10.7`
- GitHub CLI upgrade: `2.102.0` → `2.102.1`
- AWS CLI upgrade: `2.38.1` → `2.38.3`
- Google Cloud CLI upgrade: `587.0.0` → `590.0.0`
- pre-commit upgrade: `4.6.2` → `4.7.0`
- uv upgrade: `0.12.21` → `0.13.4`
- Crowdin CLI upgrade: `5.4.0` → `5.5.0`
- Preinstalled `Python 3.14` removed, replaced by `Python 3.13`
- Homebrew package upgrades

### Stack update `v2026-10-20`

- Homebrew package upgrades

### Stack update `v2026-10-15`

- New iOS 27.2 simulator device: iPhone Duo
- Bitrise CLI upgrade: `3.1.0` → `3.2.1`
- AWS CLI upgrade: `2.37.9` → `2.38.1`
- Firebase CLI upgrade: `15.32.1` → `15.33.0`
- Kotlin upgrade: `2.4.20` → `2.4.21`
- Homebrew package upgrades

### Stack update `v2026-10-06`

- Fixed: `xcodebuild` no longer hangs on a keychain prompt or fails with `-25308` when it resolves private Swift package repos over HTTPS. Homebrew's git now stores credentials through Apple's `git-credential-osxkeychain`, so Xcode's `git` can read them.
- Homebrew package upgrades

### Stack update `v2026-10-02` (released 2026-10-05)

- iOS 27.0 simulator default device list no longer includes `iPhone 17 Pro` or `iPhone 17 Pro Max` (already excluded on iOS 27.2)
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

- `applesimutils` removed: its Homebrew tap is no longer maintained and doesn't work with recent Homebrew versions. Use `xcrun simctl` instead.
- Homebrew package upgrades

### Stack update `v2026-09-18`

- AWS CLI upgraded: `2.36.47` → `2.36.48`
- Homebrew package upgrades

### Stack update `v2026-09-17`

- Homebrew package upgrades

### Stack update `v2026-09-10`

- [Xcode 27.0 RC 1](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes) (build `27A266a`) on macOS 26.6.1 (25G76)
- New iOS 27.0 simulator device types: iPhone 18 Pro, iPhone 18 Pro Max, Apple Watch Series 12 (46mm/42mm), Apple Watch Ultra 4 (49mm)
- Kotlin upgraded: `2.4.10` → `2.4.20`
- danger-swift updated to `3.23.0`
- Homebrew package upgrades

### Stack update `v2026-09-01`

- iOS 18.6 simulator runtime installed on the stack
- New preinstalled CLI tools: `1Password CLI`, `Sentry CLI`
- Flutter upgraded: `3.38.7` → `3.47.0`
- Node.js, Go, and Ruby asdf runtimes upgraded; Node.js `26.7.0` added
- Android SDK: `build-tools` upgraded to `37.0.0`, NDK upgraded to `27.3.13750724`, `platforms;android-37.1` added, `platforms;android-35` removed
- Tuist updated to `4.205.0`
- Homebrew package upgrades

### Stack update `v2026-08-25`

- [Xcode 27.0 Beta 6](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes) (build `27A5252f`) on macOS 26.6.1 (25G76)
- Homebrew package upgrades
- Tuist updated to `4.202.0`


### Stack update `v2026-08-11`

- [Xcode 27.0 Beta 5](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes) (build `27A5237l`) on macOS 26.6.1 (25G76)
- OS update 26.6.1 to address [Screen Sharing](https://support.apple.com/en-us/148170) vulnerability
- Homebrew package upgrades

Runtimes: Runtimes: iOS 18.6 is not included in this stack. If you still need it, use the [Xcode Test Without Building step](https://github.com/bitrise-steplib/bitrise-step-xcode-test-without-building) to run the required tests on an older, stable stack.

### Stack update `v2026-07-21`

- [Xcode 27.0 Beta 4](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes) (build `27A5228h`) on macOS 26.5.1 (25F80)
- Kotlin upgrade: `2.4.0` → `2.4.10`
- Bitrise CLI upgrade: `2.40.8` → `2.42.0`
- Homebrew package upgrades

### Stack update `v2026-07-07`

- [Xcode 27.0 Beta 3](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes) (build `27A5218g`) on macOS 26.5.1 (25F80)
- Homebrew package upgrades

### Stack update `v2026-06-23`

- [Xcode 27.0 Beta 2](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes) (build `27A5209h`) on macOS 26.5.1 (25F80)
- Homebrew package upgrades

### Stack update `v2026-06-09`

Initial stack release with [Xcode 27.0 Beta 1](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes) (build `27A5194q`) on macOS 26.5.1 (25F80)
