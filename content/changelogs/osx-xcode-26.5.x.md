---
title: Xcode 26.5 changelog
summary: Changelog of stack updates
type: basic_page
---

## Updates

### Stack update `v2026-12-10` (released 2026-12-14)

- [GNU version of tar](https://formulae.brew.sh/formula/gnu-tar) is now preinstalled and available in `$PATH` as `gtar`.

### Stack update `v2026-11-12` (released 2026-12-03)

- Git upgrade: `2.53.0` -> `2.56.1` to address the [Git recursive clone](https://nvd.nist.gov/vuln/detail/CVE-2026-111760) vulnerability

### Stack update `v2026-10-23` (released 2026-10-26)

- Next to [Apple's immediate certificate revocations](https://support.apple.com/en-us/149555), we untrust the [compromised eMudhra intermediate CAs](https://emudhra.we-have-a-problem.com/) in Homebrew's trust store:
  - Homebrew `ca-certificates` upgrade: `2026-05-14` -> `2026-10-20`
  - This covers OpenSSL and other tools that use Homebrew's OpenSSL trust store
- The default `curl` has been changed to Homebrew `curl`, which uses the trust store updated for the eMudhra compromise. We recommend this version of `curl`. If your workflow requires the system `curl`, call it by its full path: `/usr/bin/curl`

### Stack update `v2026-09-25` (released 2026-09-30)

- New preinstalled CLI tools: `1Password CLI`, `Sentry CLI`

### Stack update `v2026-08-13` released on `2026-08-17`

- Fix: Register the simulator app with launch services.

### Stack update `v2026-08-11`

- OS update 26.6.1 to address [Screen Sharing](https://support.apple.com/en-us/148170) vulnerability
- Bitrise CLI upgrade: `2.40.7` → `2.42.2`
- Bitrise guest agent upgrade: `2.2.0` → `2.10.1`
- Homebrew package upgrades

### Stack update `v2026-06-26`

- New preinstalled CLI tools: `ffmpeg`, `tmux`, `uv`
- Android SDK component `platforms;android-37.0` is now preinstalled

### Stack update `v2026-05-11`

Initial stack release with [Xcode 26.5](https://developer.apple.com/documentation/xcode-release-notes/xcode-26_5-release-notes) (build `17F42`) on macOS 26.2 (25C56)
