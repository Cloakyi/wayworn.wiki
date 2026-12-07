# <img src="https://cdn.modrinth.com/data/cached_images/fa84eeb7ab6355f19b77751e779c50a4ed7087b9.png" width="32" alt="Pixel pickaxe icon"> Building from source

How to compile Wayworn yourself.

## Requirements

- JDK 25
- Git

## Build

```bash
git clone https://github.com/Cloakyi/wayworn.git
cd wayworn
./gradlew build
```

This builds the Minecraft 26.3 file. For another version add the target, for example `./gradlew build -Pmc_target=1.21.11`. Targets: 1.21.11, 26.1, 26.2 and 26.3.

On Windows use `gradlew.bat build`. The jar is written to `build/libs/wayworn-<version>+<target>.jar`. The 1.21.11 build is compiled for Java 21, which is what that Minecraft version runs on.

## Tests

```bash
./gradlew runClientGameTest -Pmc_target=1.21.11 --no-configuration-cache
```

This starts a real game client and runs the client game test. To test with shaders, add `-Pwith_iris -Pshader_pack=<path to a shader pack zip>`.

## Project layout

| Path | Content |
|---|---|
| `src/main/java/dev/cloakiy/wayworn/Wayworn.java` | Entrypoint, keys and file locations |
| `src/main/java/dev/cloakiy/wayworn/TrackRecorder.java` | Turns movement into steps |
| `src/main/java/dev/cloakiy/wayworn/TrackStore.java` | Keeps the marks and saves them |
| `src/main/java/dev/cloakiy/wayworn/TrackRenderer.java` | Draws the marks |
| `src/main/java/dev/cloakiy/wayworn/Settings.java` | Settings and colour profiles |
| `src/main/java/dev/cloakiy/wayworn/WaywornScreen.java` | Settings screen |
| `src/gametest/` | Client game test |
| `versions/<target>/gradle.properties` | Minecraft and Fabric API versions per target |
| `versions/compat/` | Code that differs between Minecraft versions |
| `src/main/resources/fabric.mod.json` | Mod metadata |
| `src/main/resources/assets/wayworn/lang/` | Translations |
| `gradle.properties` | Loader and mod version, default target |

## Automated builds

| Workflow | When it runs | What it does |
|---|---|---|
| [Build](https://github.com/Cloakyi/wayworn/actions/workflows/build.yml) | Every push and pull request | Builds all four targets and keeps the jars as artifacts |
| [Publish release](https://github.com/Cloakyi/wayworn/actions/workflows/publish.yml) | When a release is published | Builds all four targets and attaches the jars to the release |

Contributions are welcome, see the [contributing guide](https://github.com/Cloakyi/wayworn/blob/main/CONTRIBUTING.md).

<br>

| | |
|:---|---:|
| [‹ FAQ](FAQ) |  |
