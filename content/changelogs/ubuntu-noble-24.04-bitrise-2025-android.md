---
title: Ubuntu Noble 24.04 - Bitrise 2025 Edition
summary: Changelog of stack updates
type: basic_page
---

## Updates

### Stack update `v2026-12-29` (released 2026-12-30)

- Fix `apt-get update` failing since 2026-12-29 because of the expired signing key of the preinstalled Kubernetes apt repository
- Update system `ca-certificates` to remove the [remaining emSign CAs](https://ubuntu.com/security/notices/USN-9225-1)
- Fastlane upgrade: `2.242.0` -> `2.243.0`
- Ubuntu package upgrades

### Stack update `v2026-11-24` (released 2026-11-25)

- Java upgrades: OpenJDK 8, 11, 17, 21, 25 patch updates to address the [Java4Shell](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) vulnerability
- Git upgrade: `2.56.0` -> `2.56.1` to address the [Git recursive clone](https://nvd.nist.gov/vuln/detail/CVE-2026-111760) vulnerability
- Android emulator upgrade: `37.2.13` -> `37.3.10`
- Android platform-tools upgrade: `37.0.1` -> `37.0.3`
- Fastlane upgrade: `2.241.2` -> `2.242.0`
- Ubuntu package upgrades

### Stack update `v2026-10-30` (released 2026-11-02)

- Android emulator upgrade: `37.2.12` -> `37.2.13`. Fixes [host memory leak in OpenGL ES emulation](https://developer.android.com/studio/releases/emulator#37-2-13), where graphics contexts, surfaces and frame buffers were not released when apps exited in the emulator.

### Stack update `v2026-10-23` (released 2026-10-26)

- Update system `ca-certificates` to untrust [compromised eMudhra intermediate CAs](https://emudhra.we-have-a-problem.com/), covering tools like curl, Python, Java and others using the system trust store
- Configure uv to use the system trust store instead of its bundled root certificates (`UV_SYSTEM_CERTS=true`), so it untrusts the compromised CAs
- pip and Node.js bundle their own root certificates and are not updated to untrust the compromised CAs, because [stable stacks don't get minor or major tool version upgrades](https://devcenter.bitrise.io/en/infrastructure/build-stacks/stack-update-policy.html), to untrust them in your build:
  - set `NODE_OPTIONS=--use-openssl-ca` for Node.js
  - run `python -m pip install --upgrade pip` for pip
- Android emulator upgrade: `37.1.11` -> `37.2.12`
- Fastlane upgrade: `2.240.1` -> `2.241.1`
- Ubuntu package upgrades

### Stack update `v2026-09-23`

- Adds [1Password CLI](https://developer.1password.com/docs/cli/) `2.38.1`
- Adds [Sentry CLI](https://docs.sentry.io/cli/) `3.6.2`
- Android emulator upgrade: `36.6.11` -> `37.1.11`
- Android platform-tools upgrade: `37.0.0` -> `37.0.1`
- Fastlane upgrade: `2.236.1` -> `2.240.1`
- Git upgrade: `2.54.0` -> `2.55.0`
- Java upgrades: OpenJDK 8, 11, 17, 21, 25 patch updates
- Ubuntu release: `24.04.4 LTS` -> `24.04.5 LTS`
- Ubuntu package upgrades

### Stack update `v2026-06-30`

- Android SDK build-tools upgrade: `36.0.0` -> `37.0.0`
- Android emulator upgrade: `36.5.11` -> `36.6.11`
- Fastlane upgrade: `2.235.0` -> `2.236.1`
- Ubuntu package upgrades

### Stack update `v2026-06-01`

- Adds Android SDK 37 and associated emulator system image. Android 37 emulator is a [16kb page size](https://developer.android.com/guide/practices/page-sizes) emulator.
- Adds [uv](https://docs.astral.sh/uv/) `0.11.8`
- Adds [ffmpeg](https://ffmpeg.org/)
- Fastlane upgrade: `2.233.0` -> `2.235.0`
- Git upgrade: `2.40.3` -> `2.40.4`
- Ubuntu package upgrades

### Stack update `v2026-04-25` (released 2026-04-27)

- Android emulator upgrade: `36.5.10` -> `36.5.11`
- Fastlane upgrade: `2.232.2` -> `2.233.0`
- Git upgrade: `2.53.0` -> `2.54.0`
- Ubuntu package upgrades

### Stack update `v2026-04-14` (released 2026-04-24)

- Android emulator upgrade: `36.3.10` -> `36.5.10`
- Android platform-tools upgrade: `36.0.2` -> `37.0.0`
- Android NDK `27.2.12479018` replaced by `27.3.13750724`
- Android SDK `build-tools;35.0.0` removed (`36.0.0` remains installed)
- Bundletool upgrade: `1.18.1` -> `1.18.3`
- Fastlane upgrade: `2.231.1` -> `2.232.2`
- GitHub CLI upgrade: `2.72.0` -> `2.86.0`
- Git upgrade: `2.52.0` -> `2.53.0`
- AWS CLI upgrade: `2.33.4` -> `2.33.14`
- Google Cloud CLI upgrade: `519.0.0` -> `555.0.0`
- Firebase CLI upgrade: `15.3.1` -> `15.5.1`
- Nix (Lix) upgrade: `2.94.0` -> `2.95.1`
- Ubuntu package upgrades

### Stack update `v2026-03-05` (released 2026-03-07)

**Update**: this release was rolled back due to infrastructure issues.

- Android emulator upgrade: `36.3.10` -> `36.4.9`
- Android platform-tools upgrade: `36.0.2` -> `37.0.0`
- Android NDK `27.2.12479018` replaced by `27.3.13750724`
- Android build-tools `35.0.0` removed (`36.0.0` remains)
- Fastlane upgrade: `2.231.1` -> `2.232.2`
- Bundletool upgrade: `1.18.1` -> `1.18.3`
- GitHub CLI upgrade: `2.72.0` -> `2.86.0`
- Google Cloud CLI upgrade: `519.0.0` -> `555.0.0`
- AWS CLI upgrade: `2.33.4` -> `2.33.14`
- Firebase CLI upgrade: `15.3.1` -> `15.5.1`
- Git upgrade: `2.52.0` -> `2.53.0`
- yq upgrade: `4.45.4` -> `4.52.2`
- Java upgrades: OpenJDK 8, 11, 17, 21, 25 patch updates
- Ubuntu release: `24.04.3 LTS` -> `24.04.4 LTS`
- Security updates for curl, openssl, libc6, libxml2, and other system packages
- `file` command is now preinstalled

### Stack update `v2026-01-22` (released 2026-01-23)

- Android NDK 27.1.12297006 added
- Fastlane upgrade: `2.230.0` -> `2.231.1`
- Ruby upgrades: `3.4.3` -> `3.4.8`, `3.3.8` -> `3.3.10`
- Ruby 4.0.1 added
- Ruby 3.2.8 removed
- Go upgrades: `1.24.3` -> `1.24.12`, added `1.25.6` (default)
- Go 1.23.9 removed
- Node.js upgrades: `22.15.0` -> `22.22.0`, `24.0.1` -> `24.13.0` (default)
- Node.js 20.19.1 removed
- NPM upgrade: `10.9.2` -> `11.6.2`
- Java: OpenJDK 25 added
- Kotlin upgrade: `2.1.21` -> `2.3.0`
- Firebase upgrade: `15.2.1` -> `15.3.1`
- Docker upgrade: `29.1.4` -> `29.1.5`
- Docker Compose upgrade: `5.0.1` -> `5.0.2`

### Stack update `v2026-01-14` (released 2026-01-15)

- [Lix](https://lix.systems/) (Nix-like) is preinstalled and configured
- `Python` additional preinstalled version: `3.14.2`
- Android emulator upgrade: `36.2.12` -> `36.3.10`

### Stack update `v2025-11-18` (released 2025-11-19)

No user-facing changes in this stack update.

### Stack update `v2025-11-13` (released 2025-11-17)

No user-facing changes in this stack update.

### Stack update `v2025-10-23` (released 2025-10-27)

- Android emulator upgrade: `36.1.9` -> `36.2.12`
- By popular demand, `build-tools;35.0.0` is also preinstalled for Android Gradle Plugin 8.x versions

### Stack update `v2025-09-30` (released 2025-10-01)

- Android emulator upgrade: `35.5.10` -> `36.1.9`
- [bundletool](https://github.com/google/bundletool) is now in `$PATH`, no need to use `java /path/to/bundletool.jar` anymore
- [crowdin CLI](https://crowdin.github.io/crowdin-cli/) is now preinstalled
- [ripgrep](https://github.com/BurntSushi/ripgrep) (`rg`) is preinstalled and available to other CLI tools and scripts
- [pre-commit](https://github.com/pre-commit/pre-commit) is now preinstalled

### Stack update `v2025-06-18`

Initial release of this new Bitrise stack based on Ubuntu 24.04.

A summary of changes compared to the Ubuntu 22.04 is [available here]({{% ref "/announcements/Ubuntu Noble 2025.md" %}}).
