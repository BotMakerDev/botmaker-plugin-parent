# CLAUDE.md

Guidance for working in **botmaker-plugin-parent**, the parent pom a BotMaker plugin names.

Read the umbrella `../CLAUDE.md` first, and `../docs/refactor/24-plugin-platform.md` §10 for what makes a jar a
plugin.

## What it is

One pom, packaging `pom`, no sources. What every plugin's pom would otherwise repeat: the contract, the toolkit
and JavaFX pinned together (`dependencyManagement`), Java 25, the compiler (3.11.0, `-parameters`), surefire, and
flatten 1.4.1 `oss` keeping `repositories` and `properties`, and antrun 3.1.0 copying the plugin's
`CHANGELOG.md` and `icon.png` into the jar as `META-INF/botmaker/changelog.md` and `icon.png` (Studio's
`PluginJarFiles`), each skipped when missing, and `maven-source-plugin` 3.3.0 attaching a `-sources.jar`, where
Studio reads a plugin's `@Migrate` rules (2026-10-28). antrun also unpacks one pinned zip into the jar
(2026-11-26): `botmaker.asset.url`, `botmaker.asset.sha256` and `botmaker.asset.into`, off while the sha256 is
empty; the download is kept in the local repository under its hash, so an offline build needs it there already.
`exec-maven-plugin` 3.6.4 runs the contract's `value.weave.Weaver` over the compiled classes at `process-classes`
(2026-12-11, spec `2026-12-11-recorded-chains-design.md`): links and factories record their calls in bot-api's
`Chains`, value types get a `$named` reference; a rerun changes nothing, so a weaver change needs `mvn clean`.
`botmaker.weave.skip` turns it off for a plugin pinning a contract older than the weaver (v0.22.0 and before).

## Rules

- **Nothing that identifies one plugin**: no `botmaker.plugin`, no `<name>`. `<properties>` are inherited.
- **No `<repositories>`**: a child finds this parent through its own, so it declares jitpack.io itself. One
  `<pluginRepository>`, jitpack.io: Maven fetches the weaver (the contract, a build plugin's dependency) from
  plugin repositories alone, and reads this one once the parent is resolved.
- **flatten is in `<plugins>`, not only `<pluginManagement>`**, so every child runs it; this pom is not
  replaced by its flattened copy (`updatePomFile` is false for packaging `pom`).
- **Pins move only by the release library** (`botmaker.studioapi.version`, `botmaker.plugintoolkit.version`),
  like every module's. A child pins this module by its `<parent><version>`, which the release library moves as a
  literal (`PomVersions.parentVersion`): any Maven mojo would first resolve the `-SNAPSHOT` parent it replaces.
- Every pin is held to JitPack's Maven 3.9.9 ceiling (umbrella § JitPack).

## Building

```bash
mvn install     # installs this pom at its main -SNAPSHOT
```

Published through JitPack. Released from the umbrella (`--plugin-parent`); the contract and the toolkit force a
release here, and a release here forces the archetype.
