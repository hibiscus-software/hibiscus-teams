# Minecraft versions

One branch, one `src/` tree, a jar for each supported Minecraft version. [Stonecutter](https://stonecutter.kikugie.dev/)
builds each version from the same sources, and comments in the code switch the parts that differ between them. Hibiscus
Lib is built the same way (its `docs/VERSIONS.md`), and each of our versions depends on Lib's build for it.

| Minecraft | NeoForge built against | Loads on | Hibiscus Lib |
|---|---|---|---|
| 26.3 | 26.3.0.84 | 26.3.0.0-beta and later | 1.4.1 and later (`+26.3`) |
| 26.4 | 26.4.0.4-beta | 26.4.0.0-beta and later | 1.5.0 and later (`+26.4`) |

## How it's laid out

- `stonecutter.json` lists the versions, and `vcs`, the one the committed code is written for (26.3).
- `stonecutter.gradle` is the root project's build script. It holds the **active** version: the one `src/` is
  currently written for, which your IDE compiles and runs.
- Each version is a subproject, `:26.3` and `:26.4`, in `versions/<minecraft_version>/`. Its `gradle.properties` sets
  `minecraft_version`, `minecraft_version_range`, `neo_version`, `neo_version_range` and `neo_version_floor`;
  everything else is in the root `gradle.properties`, including `hibiscuslib_version` (the build appends
  `+<minecraft_version>`).
- `build.gradle` is the build script for every version subproject. The active version compiles `src/` as it is; the
  others compile a copy that Stonecutter writes to `versions/<v>/build/generated/stonecutter/`, with the comments
  switched for that version.
- Jars land in `versions/<v>/build/libs/`, dev runs in `run/<v>/<run>/` (screenshots in
  `run/<v>/screenshotClient/screenshots/`).
- With a local Hibiscus Lib checkout (`settings.gradle`), each of our subprojects is built against Lib's subproject for
  the same version.

## Everyday commands

```sh
./gradlew build runGameTestServer               # every version
./gradlew :26.4:build :26.4:runGameTestServer   # one version
./gradlew :26.4:runClient                       # a dev client on 26.4
./gradlew :26.4:runScreenshotClient             # GUI screenshots on 26.4
./gradlew "Set active project to 26.4"          # switch src/ (and your IDE) to 26.4
./gradlew "Reset active project"                # back to 26.3; do this before committing
```

Commit only with 26.3 active. Switching rewrites the comments in `src/`, so a commit made with 26.4 active would
show every version-specific line as changed. `git diff` after a reset should show only your own changes.

## Writing version-specific code

The comments are Stonecutter's. Code for the version that isn't active sits inside a `/* */` comment, which
Stonecutter adds and removes when you switch:

```java
//? if >=26.4 {
/*decline.setVisible(invited);
*///?} else {
decline.visible = invited;
//?}
```

One line (an import, an annotation) can go without braces:

```java
//? if <26.4
import com.mojang.brigadier.CommandDispatcher;
```

Write the 26.3 branch live and the 26.4 one commented, as above, since 26.3 is the committed version. Then check it on
26.4 (`./gradlew :26.4:compileJava :26.4:compileScreenshotsJava`, the game tests, the screenshots).

Keep the conditions few and in one place each. What differs between 26.3 and 26.4 here:

- **Commands.** 26.4 only takes vanilla's own argument types, suggestion types and permission checks, and fails at
  server start otherwise ("Invalid argument type", "Invalid suggestion type", "Unsupported predicate"). `TeamsCommand`
  makes its arguments through `wordArg()` / `stringArg()` / `textArg()` / `intArg()` (vanilla's `StringArgument` and
  `IntegerArgument` on 26.4), its suggestions through `suggestions(...)` (a `ServerOnlyCustomSuggestion` on 26.4, given
  a command source made for the player asking), and its admin requirements through `requires(...)` (op level 2 on
  26.4, since a vanilla permission check can't ask a permissions mod). Values are still read with
  `StringArgumentType.getString` / `IntegerArgumentType.getInteger`, which work on both.
- **Suggestion helpers.** `SharedSuggestionProvider`'s statics moved to `SuggestionContext`; `suggest(...)` and
  `suggestResource(...)` in `TeamsCommand` switch between them. Online player names come from
  `server.getPlayerNames()`, which both versions have.
- **Running a command in a test.** 26.4's `Commands` keeps no dispatcher: `CommandGameTests` parses through
  `parseBox()` and runs the `ContextChain`, and asks for suggestions through `suggestionBox()`.
- **Widgets.** `AbstractWidget.visible` is protected from 26.4 (`setVisible(...)` there). Hibiscus Lib's toolkit keeps
  the render methods the same on both versions (its `docs/API.md`), so screens built on it need no conditions.

When unsure what a version calls something, unzip its decompiled sources:
`versions/<v>/build/neoForm/neoFormJoined<v>-1/steps/patchUserDev/outputs.jar`.

## Checking the oldest NeoForge

Each version's jar declares every NeoForge build from its first beta (`neo_version_range`) while compiling against
`neo_version`. To run the already compiled classes on each version's `neo_version_floor`, in a fresh Minecraft
workspace and without the build cache (otherwise the workspace for `neo_version` comes back, and the run fails with a
NoClassDefFoundError):

```sh
rm -rf versions/*/build/neoForm
./gradlew runGameTestServer -x compileJava -Pneo_floor --no-configuration-cache --no-build-cache
```

Add `runScreenshotClient -x compileScreenshotsJava` for GUI changes. Run a plain build afterwards to bring the normal
workspaces back. CI does the same in its `oldest-neoforge` job, with Gradle's cache off.

## Adding a Minecraft version

1. Hibiscus Lib needs a build for it first.
2. Add it to `versions` in `stonecutter.json`, and give it a `versions/<v>/gradle.properties` (copy the newest one,
   then set the Minecraft and NeoForge versions).
3. `./gradlew :<v>:compileJava :<v>:compileScreenshotsJava` shows what changed. Fix each difference with a condition,
   or with code that works on every version.
4. `./gradlew build runGameTestServer`, the oldest-NeoForge check, and `runScreenshotClient` on the new version: look
   over the screenshots against an older version's.
5. Add the version to the table at the top, the README, CHANGELOG.md, and check CurseForge knows the game version.

To drop a version, take it out of `stonecutter.json`, delete its `versions/<v>/` directory, and remove the conditions
only it needed.
