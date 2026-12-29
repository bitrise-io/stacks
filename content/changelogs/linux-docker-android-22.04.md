---
title: Ubuntu 22.04 for Android & Docker
summary: Changelog of stack updates
type: basic_page
---

Read the [deprecation announcement]({{% ref "/announcements/Deprecating Ubuntu 22.04" %}}) for a migration guide.

## Updates

### Stack update `v2026-12-29` (released 2026-12-30)

- Java upgrades: OpenJDK 8, 11, 17, 21 patch updates (includes fix for [Java4Shell](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) mentioned in below notice)
- Git upgrade: `2.54.0` -> `2.56.1` (includes fix for [Git recursive clone](https://nvd.nist.gov/vuln/detail/CVE-2026-111760))
- Update system `ca-certificates` (includes the system trust store fix for the [compromised eMudhra CAs](https://emudhra.we-have-a-problem.com/) mentioned in below notice and removal of the [remaining emSign CAs](https://ubuntu.com/security/notices/USN-9225-1))
- Android emulator upgrade: `36.5.11` -> `37.3.10`
- Android platform-tools upgrade: `37.0.0` -> `37.0.3`
- Fastlane upgrade: `2.235.0` -> `2.243.0`
- Git LFS upgrade: `3.7.1` -> `3.8.1`
- Ubuntu package upgrades

### Notice `v2026-11-25`

{{< hint warning >}}
This stack is [frozen](https://devcenter.bitrise.io/en/infrastructure/build-stacks/stack-update-policy.html) and doesn't receive updates, so it stays affected by the [Java4Shell](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) vulnerability in OpenJDK 17 and 21 and the [Git recursive clone](https://nvd.nist.gov/vuln/detail/CVE-2026-111760) vulnerability.

To install the fixed packages, run this in the beginning of your builds:

```bash
apt-get update && apt-get install -y git openjdk-17-jdk openjdk-21-jdk
```

Migrate to the current stable stack, [Ubuntu Noble 24.04 - Bitrise 2025 Edition](/stack_reports/ubuntu-noble-24.04-bitrise-2025-android/), to receive tool updates and security patches.
{{< /hint >}}

### Notice `v2026-10-26`

{{< hint warning >}}
This stack is [frozen](https://devcenter.bitrise.io/en/infrastructure/build-stacks/stack-update-policy.html) and doesn't receive updates, so the system trust store still trusts the [compromised eMudhra intermediate CAs](https://emudhra.we-have-a-problem.com/).

To install the [fixed package](https://ubuntu.com/security/notices/USN-8944-1) and untrust them, run this in the beginning of your builds:

```bash
apt-get update && apt-get install -y ca-certificates
```

Java, pip and Node.js bundle their own root certificates and stay affected.

Migrate to the current stable stack, [Ubuntu Noble 24.04 - Bitrise 2025 Edition](/stack_reports/ubuntu-noble-24.04-bitrise-2025-android/), to receive tool updates and security patches.
{{< /hint >}}

### Stack update `v2026-09-23`

No user-facing changes in this stack update.

### Stack update `v2026-06-01`

- Fastlane upgrade: `2.233.0` -> `2.235.0`
- Ubuntu package upgrades

### Stack update `v2026-04-25` (released 2026-04-27)

- Android emulator upgrade: `36.5.10` -> `36.5.11`
- Fastlane upgrade: `2.232.2` -> `2.233.0`
- Git upgrade: `2.53.0` -> `2.54.0`
- Ubuntu package upgrades

### Stack update `v2026-04-14` (released 2026-04-24)

{{< hint warning >}}
This stack is approaching its end-of-life and will be frozen soon according to the [stack update policy](https://devcenter.bitrise.io/en/infrastructure/build-stacks/stack-update-policy.html). Consider migrating to the [Ubuntu Noble 24.04 - Bitrise 2025 Edition](/stack_reports/ubuntu-noble-24.04-bitrise-2025-android/) stack to continue receiving updates.
{{< /hint >}}

- Android emulator upgrade: `36.4.9` -> `36.5.10`
- Nix (Lix) upgrade: `2.94.0` -> `2.95.1`
- Ubuntu package upgrades

### Stack update `v2026-03-05` (released 2026-03-07)

- Android emulator upgrade: `36.3.10` -> `36.4.9`
- Android platform-tools upgrade: `36.0.2` -> `37.0.0`
- Git upgrade: `2.52.0` -> `2.53.0`
- Java upgrades: OpenJDK 8, 11, 17, 21 patch updates
- Security updates for curl, openssl, libc6, libxml2, jq, and other system packages
- `file` command is now preinstalled

### Stack update `v2026-01-22` (released 2026-01-23)

No user-facing changes in this stack update.

### Stack update `v2026-01-14` (released 2026-01-15)

- [Lix](https://lix.systems/) (Nix-like) is preinstalled and configured
- Android emulator upgrade: `36.2.12` -> `36.3.10`

### Stack update `v2025-11-18` (released 2025-11-19)

No user-facing changes in this stack update.

### Stack update `v2025-11-13` (released 2025-11-17)

No user-facing changes in this stack update.

### Stack update `v2025-10-23` (released 2025-10-27)

- Android emulator upgrade: `36.1.9` -> `36.2.12`

### Stack update `v2025-09-30` (released 2025-10-01)

- Android emulator upgrade: `35.5.10` -> `36.1.9`
- [crowdin CLI](https://crowdin.github.io/crowdin-cli/) is now preinstalled
- [ripgrep](https://github.com/BurntSushi/ripgrep) (`rg`) is preinstalled and available to other CLI tools and scripts
- [pre-commit](https://github.com/pre-commit/pre-commit) is now preinstalled

### Stack update `v2025-06-18` (released 2025-06-19)

No user-facing changes.

### Stack update `v2025-05-23` (released 2025-05-26)

- Android emulator upgrade: `35.4.9` -> `35.5.10`
- `Ruby` additional preinstalled version: `3.3.7`

### Stack update `v2025-04-25` (released 2025-04-28)

- Linux kernel upgrade that addresses the hanging Node.js process issue. [More details here](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/2106105)

### Stack update `v2025-04-23` (released 2025-04-24)

- Android SDK `build-tools` package additional preinstalled version: `35.0.0`
- Node.js additional preinstalled version: `22.14.0`
- Ubuntu package upgrades

### Stack update `v2025-03-26` (released 2025-03-28)

- Android SDK `build-tools` package upgrade: `34.0.0` -> `35.0.1`
- Android emulator upgrade: `35.2.10` -> `35.4.9`
- Ubuntu package upgrades

### Stack update `v2024-12-06` (released 2024-12-10)

- Ubuntu package upgrades
- [GitHub CLI](https://cli.github.com/) is now preinstalled (at version `2.63.2`)
- Tooling version updates:
    - Ruby `3.1.5` → `3.1.6`
    - Ruby `3.2.4` → `3.2.5`
    - Ruby `3.3.4` → `3.3.5`

    - Go `1.21.10` → `1.21.13`
    - Go `1.22.3` → `1.22.7`

    - NodeJS `18.20.2` → `18.20.4`
    - NodeJS `20.13.1` → `20.17.0`

    - Python `3.12.2` → `3.12.6`

- Enhanced retry mechanism for asdf version installs with the following environment variables: `RUBY_BUILD_CURL_OPTS`, `PYTHON_BUILD_CURL_OPTS`, and `NODE_BUILD_CURL_OPTS` set to `--retry 5 --retry-delay 2 --retry-all-errors` to improve download reliability.


### Stack update `v2024-11-04`

- Android emulator upgrade: `35.1.20` -> `35.2.10`
- Ubuntu package upgrades

### Stack update `v2024-09-06`

- Tool upgrades:
    - Android emulator `34.2.15` -> `35.1.20`
    - Ruby `3.3.1` → `3.3.4`
- The Android 15 SDK components are now preinstalled (`platforms;android-35` and `system-images;android-35;google_apis;x86_64`).
- The Android 12 (version code 32) SDK components are no longer preinstalled as we keep only the last 3 versions preinstalled.
- The Google Cloud CLI `alpha` and `beta` components are now preinstalled, which lets you run [gcloud beta firebase](https://cloud.google.com/sdk/gcloud/reference/beta/firebase) subcommands.
- [pipx](https://github.com/pypa/pipx) is now installed, which lets you install and run Python executables without manually creating virtualenvs.
- Fix for running private steps in workflows via SSH git URLs. An SSH agent is now automatically started in the background (just like on macOS stacks) and the keys configured by the [Activate SSH key step](https://github.com/bitrise-steplib/steps-activate-ssh-key) are correctly used when downloading private steps.

### Stack update `v2024-06-06` (released 2024-07-11)

- Libraries required to compile Ruby from source are now preinstalled. Previously, some Ruby versions failed to build when running `asdf install ruby x.y.z`.
- Android emulator update: `34.2.14` -> `34.2.15`
- Various Ubuntu package upgrades


### Stack update `v2024-05-29`

- Tool upgrades
    - Android emulator `34.1.20` -> `34.2.14`
    - Ruby `3.1.4` → `3.1.5`
    - Ruby `3.2.3` → `3.2.4`
    - Ruby `3.3.0` → `3.3.1`
    - Go `1.21.6` → `1.21.10`
    - Go `1.22.0` → `1.22.3`
    - Node.js `18.19.1` -> `18.20.2`
    - Node.js `20.11.1` → `20.13.1`
    - Node.js `21.6.2` → `21.7.3`
    - Kotlin (system-wide) `2.0.0-Beta3` -> `2.0.0`

### Stack update `v2024-04-22`

- Android emulator upgrade: `34.1.19` -> `34.1.20`
- Fixed building OpenSSL-related dependencies (e.g. Ruby gems) from source by preinstalling the `libssl-dev` package
- Added an [Automated Test Device](https://developer.android.com/studio/test/gradle-managed-devices#gmd-atd) emulator system image (`system-images;android-34;aosp_atd;x86_64`)
- The Docker daemon is now configured to use `mirror.gcr.io` as a registry mirror ([more info](https://cloud.google.com/artifact-registry/docs/pull-cached-dockerhub-images))

### Stack update `v2024-03-18`

- Android emulator upgrade: `33.1.24` -> `34.1.19`
- Go `1.22` is now preinstalled, `1.20` is no longer installed
- Node.js minor and patch version upgrades (Node 18, 20, 21)

### Stack update `v2024-02-05` (released 2024-02-08)

- The `build-essential` meta-package (containing `gcc`, `libc-dev`, `make` and other packages) is now instaled. This fixes Ruby gem installs that depend on native code compilation.
- The `bzip` package and CLI command are now installed

### Stack update `v2024-01-24`

Initial release of this new stack based on Ubuntu 22.

A summary of changes compared to the Ubuntu 20.04 is [available here]({{% ref "/announcements/Ubuntu 22.md" %}}).

