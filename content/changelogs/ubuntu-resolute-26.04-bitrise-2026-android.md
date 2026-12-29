---
title: Ubuntu Resolute 26.04 - Bitrise 2026 Edition
summary: Changelog of stack updates
type: basic_page
---

## Updates

### Stack update `v2026-12-29` (released 2026-12-30)

- Fastlane upgrade: `2.242.0` -> `2.243.0`
- Firebase CLI upgrade: `15.37.0` -> `16.0.1`
- OpenUPM CLI upgrade: `4.5.3` -> `6.0.0`
- 1Password CLI upgrade: `2.42.0` -> `2.44.0`
- AWS CLI upgrade: `2.42.2` -> `2.44.9`
- Bitrise CLI upgrade: `3.4.1` -> `3.6.0`
- Docker upgrade: `29.10.0` -> `29.10.2`
- Docker Compose upgrade: `5.8.0` -> `5.8.1`
- GitHub CLI upgrade: `2.105.0` -> `2.108.0`
- Google Cloud CLI upgrade: `594.0.1` -> `596.0.2`
- Sentry CLI upgrade: `3.8.2` -> `3.8.4`
- uv upgrade: `0.13.9` -> `0.14.0`
- yq upgrade: `4.54.3` -> `4.55.1`
- Update system `ca-certificates` (includes removal of the [remaining emSign CAs](https://ubuntu.com/security/notices/USN-9225-1))
- Ubuntu package upgrades

### Stack update `v2026-11-24` (released 2026-11-25)

- Java upgrades: OpenJDK 8, 11, 17, 21, 25 patch updates to address the [Java4Shell](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) vulnerability
- Git upgrade: `2.56.0` -> `2.56.1` to address the [Git recursive clone](https://nvd.nist.gov/vuln/detail/CVE-2026-111760) vulnerability
- Adds Node.js `26.13.0` (default remains `24`)
- Android emulator upgrade: `37.2.13` -> `37.3.10`
- Android platform-tools upgrade: `37.0.1` -> `37.0.3`
- Fastlane upgrade: `2.241.2` -> `2.242.0`
- Ubuntu package upgrades

### Stack update `v2026-10-30` (released 2026-11-02)

- Android emulator upgrade: `37.2.12` -> `37.2.13`. Fixes [host memory leak in OpenGL ES emulation](https://developer.android.com/studio/releases/emulator#37-2-13), where graphics contexts, surfaces and frame buffers were not released when apps exited in the emulator.

### Stack update `v2026-10-23` (released 2026-10-26)

- Update system `ca-certificates` to untrust [compromised eMudhra intermediate CAs](https://emudhra.we-have-a-problem.com/), covering tools like curl, Python, Java and others using the system trust store
- Update tools that bundle their own root certificates to versions that untrust the compromised CAs: pip, uv and Node.js
- Android Emulator upgrade: `37.1.11` -> `37.2.12`
- Node.js upgrade: `22.22.3` -> `22.23.4`, `24.16.0` -> `24.22.1`
- NPM upgrade: `11.13.0` -> `11.19.1`
- uv upgrade: `0.12.18` -> `0.13.5`
- Fastlane upgrade: `2.240.1` -> `2.241.1`
- Ubuntu package upgrades

### Stack update `v2026-09-23`

- Adds [1Password CLI](https://developer.1password.com/docs/cli/) `2.39.0`
- Adds [Sentry CLI](https://docs.sentry.io/cli/) `3.8.0`
- Android Emulator upgrade: `36.6.11` -> `37.1.11`
- Fastlane upgrade: `2.236.1` -> `2.240.1`
- AWS CLI upgrade: `2.35.12` -> `2.37.0`
- Docker upgrade: `29.6.1` -> `29.8.1`
- Docker Compose upgrade: `5.2.0` -> `5.5.1`
- Firebase CLI upgrade: `15.22.3` -> `15.30.2`
- GitHub CLI upgrade: `2.95.0` -> `2.101.0`
- Google Cloud CLI upgrade: `575.0.0` -> `586.0.0`
- Bitrise CLI upgrade: `2.40.8` -> `2.45.0`
- uv upgrade: `0.11.26` -> `0.12.18`
- yq upgrade: `4.53.3` -> `4.53.6`
- Ubuntu package upgrades

### Stack update `v2026-06-30`

Adds Android SDK Build-Tools 37 and removes Build-Tools 36.

- Android Emulator upgrade: `36.5.11` -> `36.6.11`
- Fastlane upgrade: `2.235.0` -> `2.236.1`
- AWS CLI upgrade: `2.34.56` -> `2.35.12`
- Docker upgrade: `29.5.2` -> `29.6.1`
- Docker Compose upgrade: `5.1.4` -> `5.2.0`
- Firebase CLI upgrade: `15.19.0` -> `15.22.3`
- GitHub CLI upgrade: `2.93.0` -> `2.95.0`
- Google Cloud CLI upgrade: `570.0.0` -> `575.0.0`
- Bitrise CLI upgrade: `2.40.4` -> `2.40.8`
- uv upgrade: `0.11.17` -> `0.11.26`
- yq upgrade: `4.53.2` -> `4.53.3`
- Ubuntu package upgrades

### Stack update `v2026-06-01`

Adds Android SDK 37 and removes Android SDK 34.
Standardizes all pre-installed Android emulator system images to [16kb page size](https://developer.android.com/guide/practices/page-sizes) emulators.

- Adds [uv](https://docs.astral.sh/uv/) `0.11.17`
- Fastlane upgrade: `2.233.0` -> `2.235.0`
- Google Cloud CLI upgrade: `565.0.0` -> `570.0.0`
- AWS CLI upgrade: `2.34.37` -> `2.34.56`
- Docker upgrade: `29.4.1` -> `29.5.2`
- Docker Compose upgrade: `5.1.3` -> `5.1.4`
- Firebase CLI upgrade: `15.15.0` -> `15.19.0`
- GitHub CLI upgrade: `2.91.0` -> `2.93.0`
- Node.js upgrade: `22.22.0` -> `22.22.3`
- NPM upgrade: `11.6.2` -> `11.13.0`
- Ubuntu package upgrades

### Stack update `v2026-05-29`

Initial release of this new Linux stack. The stack is based on [Ubuntu 26.04 LTS](https://documentation.ubuntu.com/release-notes/26.04/), with further customizations and changes by Bitrise.

Compared to the previous Linux stack, [Ubuntu Noble 24.04 - Bitrise 2025 Edition]({{% ref "../stack_reports/ubuntu-noble-24.04-bitrise-2025-android.md" %}}), the following breaking changes could affect your builds:

#### `ubuntu` as the default user

Previously, builds were running as `root` by default. The root user and passwordless sudo is still available, but the default user is now `ubuntu`.

This change could case issues in two scenarios:

1. If your custom scripts rely on the elevated user (such as running `apt-get install` without `sudo`), you need to update your scripts to use `sudo`.
2. Hardcoded paths in scripts that include the username (such as `/home/root/.gradle`). Replace hardcoded parts with env vars like `$HOME` or `$USER`.

#### Ubuntu core packages

Updated system libraries and tools might cause unexpected issues when compiling C/C++ projects. Notable package updates in Ubuntu 26.04:

| Package           | Noble (24.04 LTS)       | Resolute (26.04 LTS)        |
| ----------------- | ----------- | --------------- |
| glibc             | 2.39        | **2.43**        |
| curl              | 8.5         | **8.18.0**      |
| GCC               | 13          | **15**          |
| LLVM/Clang        | 20          | **21**          |
| OpenSSL           | 3.0         | **3.5**         |

For all details and changes, check out the [Ubuntu 26.04 release notes](https://documentation.ubuntu.com/release-notes/26.04/).
