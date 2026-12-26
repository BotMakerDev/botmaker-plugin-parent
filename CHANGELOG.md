# Changelog

All notable changes to `botmaker-plugin-parent`.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this module uses
[semantic versioning](https://semver.org/). The release refuses to cut a version with no section here.

## [Unreleased]

### Changed

- Takes the plugin contract, the toolkit, the plugin host and botmaker-java of the same release.

## [0.10.1] — 2026-12-23

### Changed

- Built against botmaker-plugin-host 0.17.1 (was 0.17.0).
- Built against botmaker-java 0.8.0 (was 0.7.0).

## [0.10.0] — 2026-12-21

### Changed

- Built against botmaker-studio-api 0.24.0 (was 0.23.0).
- Built against botmaker-plugin-toolkit 0.21.0 (was 0.20.0).
- Built against botmaker-plugin-host 0.17.0 (was 0.16.1).
- Built against botmaker-java 0.7.0 (was 0.6.1).

## [0.9.1] — 2026-12-15

### Changed

- Built against botmaker-plugin-host 0.16.1 (was 0.16.0).
- Built against botmaker-java 0.6.1 (was 0.6.0).

## [0.9.0] — 2026-12-14

### Added

- `botmaker-plugin-host` and `botmaker-java` pinned (2026-12-14), version only: a plugin declares both at `test`
  with no version and tests its editor's edit with `Exprs.read` and `Exprs.write`. No managed scope, so a plugin
  that gets them through the SDK keeps them at run time. This parent is now tagged after both.

### Changed

- CI installs botmaker-bot-api before the contract, which depends on it.
- Built against botmaker-studio-api 0.23.0 (was 0.22.0).
- Built against botmaker-plugin-toolkit 0.20.0 (was 0.19.0).
- Built against botmaker-plugin-host 0.16.0.
- Built against botmaker-java 0.6.0.

## [0.8.0] — 2026-11-30

### Changed

- Built against botmaker-studio-api 0.22.0 (was 0.21.0).
- Built against botmaker-plugin-toolkit 0.19.0 (was 0.18.0).

## [0.7.0] — 2026-11-27

### Added

- A plugin can ship files it does not build: `botmaker.asset.url`, `botmaker.asset.sha256` and
  `botmaker.asset.into` unpack one pinned zip into the jar. Nothing happens while the sha256 is empty.

### Changed

- Built against botmaker-studio-api 0.21.0 (was 0.20.0).
- Built against botmaker-plugin-toolkit 0.18.0 (was 0.17.2).

## [0.6.2] — 2026-11-24

### Changed

- Built against botmaker-studio-api 0.20.0 (was 0.19.1).
- Built against botmaker-plugin-toolkit 0.17.2 (was 0.17.1).

## [0.6.1] — 2026-11-22

### Changed

- Built against botmaker-studio-api 0.19.1 (was 0.19.0).
- Built against botmaker-plugin-toolkit 0.17.1 (was 0.17.0).

## [0.6.0] — 2026-11-21

### Changed

- Every file of this repository states its license and copyright by REUSE (`REUSE.toml`, `LICENSES/`), checked by
  the `reuse` workflow on each push; a plugin inherits none of it.
- This repository is licensed under PolyForm Noncommercial 1.0.0, copyright LiQiyeDev: free for any noncommercial
  use, commercial use needs a license from LiQiyeDev. Releases up to v0.5.0 stay CC0 1.0. The pom declares no
  `<licenses>`, so a plugin naming this parent inherits none.
- Built against botmaker-studio-api 0.19.0 (was 0.18.0).
- Built against botmaker-plugin-toolkit 0.17.0 (was 0.16.0).

## [0.5.0] — 2026-11-16

### Changed

- Built against botmaker-studio-api 0.18.0 (was 0.17.1).
- Built against botmaker-plugin-toolkit 0.16.0 (was 0.15.1).

## [0.4.1] — 2026-11-13

### Changed

- Built against botmaker-studio-api 0.17.1 (was 0.17.0).
- Built against botmaker-plugin-toolkit 0.15.1 (was 0.15.0).

## [0.4.0] — 2026-11-10

Re-released for updated upstream pins; the only change is to `pom.xml`, and no source changed.

### Changed

- Built against botmaker-studio-api 0.17.0 (was 0.15.0).
- Built against botmaker-plugin-toolkit 0.15.0 (was 0.14.0).

## [0.3.0] — 2026-11-10

No source changes since v0.2.1; re-released for updated upstream pins.

No source changes since v0.2.0; re-released for updated upstream pins.

### Fixed

- **CI on a release tag resolves the released contract and toolkit**: its probe pom declares jitpack.io, as a
  plugin does. v0.1.0's CI failed on that alone; the tag itself resolves.

## [0.2.1] — 2026-11-01

No source changes since v0.2.0; re-released for updated upstream pins.

### Fixed

- **CI on a release tag resolves the released contract and toolkit**: its probe pom declares jitpack.io, as a
  plugin does. v0.1.0's CI failed on that alone; the tag itself resolves.

## [0.2.0] — 2026-11-01

### Fixed

- **CI on a release tag resolves the released contract and toolkit**: its probe pom declares jitpack.io, as a
  plugin does. v0.1.0's CI failed on that alone; the tag itself resolves.

## [0.1.0] — 2026-10-28

### Added

- **The parent pom a BotMaker plugin names** (2026-10-27). `dependencyManagement` pins `botmaker-studio-api`,
  `botmaker-plugin-toolkit` and `javafx-controls` (`provided`) together; Java 25 and UTF-8; the compiler at
  3.11.0 with `-parameters`, surefire 3.2.5, and flatten 1.4.1 in `oss` mode keeping `repositories` and
  `properties`, so a plugin's published pom keeps `<botmaker.plugin>` and names no parent.
- **A plugin's changelog and icon in its jar** (2026-10-28): antrun copies `CHANGELOG.md` to
  `META-INF/botmaker/changelog.md` (Studio's upgrade dialog shows the sections a bot crosses) and `icon.png` to
  `META-INF/botmaker/icon.png` (shown beside the plugin's name). Either may be missing.
- **A `-sources.jar` beside every plugin jar** (2026-10-28): `maven-source-plugin` 3.3.0 (`jar-no-fork`), so
  Studio can read the `@Migrate` rules a plugin ships beside a `@Deprecated(forRemoval = true)` element.
