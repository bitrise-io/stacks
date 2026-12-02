---
title: macOS minimal changelog
summary: Changelog of stack updates
type: basic_page
---

Please note:

- **Disk space**: the minimal stack is exempt from the 100 GB free space guarantee.
- **Update timing**: updates are best effort. Our 24-hour SLO for Xcode updates doesn't extend to this stack. Update speed is still our priority for this stack, but new macOS versions often introduce breaking changes to image creation automation, making an aggressive SLO unfeasible.
- **Stack contents**: the minimal stack does not include the entire suite of pre-installed tools that would be found on other Xcode stacks, including simulator runtimes and Android tooling.

## Updates

### Stack update `v2026-12-01` (released 2026-12-02)

- [Xcode 27.2](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_2-release-notes) (build `27B52`)
- macOS update `27.2 (26B123)` -> `27.2.1 (26B131)`
- Git upgrade: `2.56.0` -> `2.56.1`
- GitHub CLI upgrade: `2.103.3` -> `2.106.0`
- yq upgrade: `4.54.1` -> `4.54.3`
- AWS CLI upgrade: `2.38.6` -> `2.43.0`
- Google Cloud CLI upgrade: `590.0.1` -> `594.0.1`
- Mercurial upgrade: `7.2.4` -> `7.2.5`
- 1Password CLI upgrade: `2.41.1` -> `2.42.0`
- CMake upgrade: `4.4.4` -> `4.5.1`
- OpenVPN upgrade: `2.7.8` -> `2.7.9`
- ripgrep upgrade: `15.2.0` -> `16.0.0`
- Fastlane upgrade: `2.241.2` -> `2.242.0`
- pipx upgrade: `1.18.4` -> `1.19.2`
- uv upgrade: `0.13.6` -> `0.13.10`
- Java upgrades: OpenJDK 11, 17, 21, 25 patch updates
- Preinstalled `Python 3.13` removed, replaced by `Python 3.14`
- `gnu-tar` is now preinstalled
- Homebrew `double-conversion` removed
- Homebrew `aom` upgrade: `3.15.2` -> `3.15.3`
- Homebrew `apr-util` upgrade: `1.6.5` -> `1.6.6`
- Homebrew `aws-c-auth` upgrade: `1.0.2` -> `1.1.0`
- Homebrew `aws-c-common` upgrade: `1.0.3` -> `1.0.6`
- Homebrew `aws-c-http` upgrade: `1.1.1` -> `1.3.1`
- Homebrew `aws-c-io` upgrade: `1.1.1` -> `1.1.2`
- Homebrew `aws-c-mqtt` upgrade: `1.1.2` -> `1.1.5`
- Homebrew `aws-c-s3` upgrade: `1.4.1` -> `1.5.2`
- Homebrew `bazelisk` upgrade: `1.30.0` -> `1.31.0`
- Homebrew `ca-certificates` upgrade: `2026-10-20` -> `2026-11-05`
- Homebrew `dav1d` upgrade: `1.5.4` -> `1.5.5`
- Homebrew `edencommon` upgrade: `2026.10.19.00` -> `2026.11.30.00`
- Homebrew `fb303` upgrade: `2026.10.19.00` -> `2026.11.30.00`
- Homebrew `fbthrift` upgrade: `2026.10.19.00` -> `2026.11.30.00`
- Homebrew `ffmpeg` upgrade: `9.0.2` -> `9.1`
- Homebrew `fizz` upgrade: `2026.10.19.00` -> `2026.11.30.00`
- Homebrew `flow` upgrade: `0.337.0` -> `0.343.0`
- Homebrew `fmt` upgrade: `12.2.0` -> `12.2.1`
- Homebrew `folly` upgrade: `2026.10.19.00` -> `2026.11.30.00`
- Homebrew `fontconfig` upgrade: `2.18.3` -> `2.18.4`
- Homebrew `freetds` upgrade: `1.5.20` -> `1.6`
- Homebrew `glib` upgrade: `2.90.1` -> `2.90.2`
- Homebrew `gnutls` upgrade: `3.8.13` -> `3.8.14`
- Homebrew `groovy` upgrade: `6.0.0` -> `6.0.1`
- Homebrew `harfbuzz` upgrade: `15.0.0` -> `15.2.0`
- Homebrew `imagemagick` upgrade: `7.1.2-34` -> `7.1.2-36`
- Homebrew `jpeg-turbo` upgrade: `3.2.0` -> `3.2.1`
- Homebrew `krb5` upgrade: `1.22.2` -> `1.22.3`
- Homebrew `libksba` upgrade: `1.8.1` -> `1.9.1`
- Homebrew `libnghttp2` upgrade: `1.70.0` -> `1.71.0`
- Homebrew `libnghttp3` upgrade: `1.18.0` -> `1.19.0`
- Homebrew `libngtcp2` upgrade: `1.25.0` -> `1.26.0`
- Homebrew `libpq` upgrade: `18.6` -> `19.0`
- Homebrew `libyaml` upgrade: `0.2.5` -> `0.2.7`
- Homebrew `little-cms2` upgrade: `2.19.1` -> `2.20`
- Homebrew `lz4` upgrade: `1.10.0` -> `1.11.1`
- Homebrew `openjdk` upgrade: `27.0.1.0.3` -> `27.0.1.1`
- Homebrew `p11-kit` upgrade: `0.26.5` -> `0.26.6`
- Homebrew `parallel` upgrade: `20260922` -> `20261122`
- Homebrew `php` upgrade: `8.5.12` -> `8.6.0`
- Homebrew `pkgconf` upgrade: `3.0.10` -> `3.0.11`
- Homebrew `ruby-build` upgrade: `20261023` -> `20261130`
- Homebrew `s2n` upgrade: `1.7.12` -> `1.7.14`
- Homebrew `screen` upgrade: `5.0.2` -> `5.0.3`
- Homebrew `sdl3` upgrade: `3.4.18` -> `3.4.20`
- Homebrew `sonar-scanner` upgrade: `8.2.0.6438` -> `8.5.0.16571`
- Homebrew `svt-av1` upgrade: `4.2.0` -> `4.3.0`
- Homebrew `telegraf` upgrade: `1.40.2` -> `1.40.4`
- Homebrew `wangle` upgrade: `2026.10.19.00` -> `2026.11.30.00`
- Homebrew `watchman` upgrade: `2026.10.19.00` -> `2026.11.30.00`
- Homebrew `xcodegen` upgrade: `2.46.0` -> `2.49.0`
- Homebrew `xcodes` upgrade: `2.1.0` -> `2.2.1`
- Homebrew `zlib` upgrade: `1.3.2` -> `1.4`
- Homebrew `zstd` upgrade: `1.5.7` -> `1.6.0`

### Stack update `v2026-10-27` (released 2026-10-28)

- macOS update `27.2 beta 2 (26B5091g)` -> `27.2 (26B123)`
- Homebrew `ca-certificates` upgrade: `2026-08-13` -> `2026-10-20`, as part of untrusting the [compromised eMudhra intermediate CAs](https://emudhra.we-have-a-problem.com/)
- Bitrise CLI upgrade: `2.45.0` -> `3.2.1`
- Bitrise guest agent upgrade: `2.10.1` -> `2.10.2`
- Git upgrade: `2.55.0` -> `2.56.0`
- Git LFS upgrade: `3.8.0` -> `3.8.1`
- GitHub CLI upgrade: `2.101.0` -> `2.103.3`
- yq upgrade: `4.53.6` -> `4.54.1`
- AWS CLI upgrade: `2.36.50` -> `2.38.6`
- Google Cloud CLI upgrade: `586.0.0` -> `590.0.1`
- 1Password CLI upgrade: `2.39.0` -> `2.41.1`
- CMake upgrade: `4.4.3` -> `4.4.4`
- OpenVPN upgrade: `2.7.7` -> `2.7.8`
- Fastlane upgrade: `2.240.1` -> `2.241.2`
- Kotlin upgrade: `2.4.20` -> `2.4.21`
- LicensePlist upgrade: `3.28.2` -> `3.28.3`
- Go upgrade: `1.26.7` -> `1.26.10`, `1.27.0` -> `1.27.3`
- Node.js upgrade: `22.23.2` -> `22.23.4`, `24.19.0` -> `24.22.1`, `26.7.0` -> `26.12.1`
- NPM upgrade: `11.17.0` -> `11.19.1`
- Java upgrades: OpenJDK 17, 21, 25 patch updates
- pre-commit upgrade: `4.6.2` -> `4.7.0`
- uv upgrade: `0.12.17` -> `0.13.6`
- `applesimutils` removed: its Homebrew tap is no longer maintained and doesn't work with recent Homebrew versions. Use `xcrun simctl` instead.
- `aria2` removed
- Homebrew package upgrades

### Stack update `v2026-09-22`

- Update macOS 27.0 to [27.2 beta 2](https://developer.apple.com/documentation/macos-release-notes/macos-27_2-release-notes) (`26B5091g`)
- Homebrew package upgrades

### Stack update `v2026-08-26`

- Update macOS 27.0 to beta 7 (`26A5421a`)
- Homebrew package upgrades

### Stack update `v2026-08-25`

Update macOS 27.0 to beta 5 (`26A5406e`).

### Stack update `v2026-07-23`

Initial stack release on macOS 27.0 (`26A5388g`). This is a new stack which omits simulator runtimes.
