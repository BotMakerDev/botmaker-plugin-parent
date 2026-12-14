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
The weave step (2026-12-11) is gone (2026-12-14): a plugin's values are edited as the bot wrote them, an `Expr`.

## Rules

- **Nothing that identifies one plugin**: no `botmaker.plugin`, no `<name>`. `<properties>` are inherited.
- **No `<repositories>`**: a child finds this parent through its own, so it declares jitpack.io itself.
- **flatten is in `<plugins>`, not only `<pluginManagement>`**, so every child runs it; this pom is not
  replaced by its flattened copy (`updatePomFile` is false for packaging `pom`).
- **plugin-host and botmaker-java are managed by version only** (2026-12-14, plan
  `2026-12-13-plugin-expressions.md` phase 12): a plugin's test reads and writes an `Expr` through plugin-host's
  `Exprs`, declared at `test` by the plugin. Never a managed scope: it would also apply where a plugin gets both
  through the SDK, which needs them at run time. So this parent is tagged after both.
- **Pins move only by the release library** (`botmaker.studioapi.version`, `botmaker.plugintoolkit.version`,
  `botmaker.pluginhost.version`, `botmaker.java.version`),
  like every module's. A child pins this module by its `<parent><version>`, which the release library moves as a
  literal (`PomVersions.parentVersion`): any Maven mojo would first resolve the `-SNAPSHOT` parent it replaces.
- Every pin is held to JitPack's Maven 3.9.9 ceiling (umbrella § JitPack).

## Building

```bash
mvn install     # installs this pom at its main -SNAPSHOT
```

Published through JitPack. Released from the umbrella (`--plugin-parent`); the contract and the toolkit force a
release here, and a release here forces the archetype.
