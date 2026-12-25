# CROWN FriendTag 1.0.0 (by CROWN_SPIDER)
Client-side Fabric mod. Press M, pick a player, Add Friend: a cyan F appears left of their name tag.

Target: Minecraft 26.4 (`~26.4`), Java 25, Fabric Loader 0.20.1+, Fabric API 0.169.4+26.4.

## Build
Local: install JDK 25, then `gradlew.bat build` (Windows) or `./gradlew build`.
Online: upload this folder's contents (including `.github`) to a GitHub repo, open Actions, run "build", download `crown-friendtag-jar`.
The JAR is `build/libs/crown-friendtag-1.0.0.jar`.

## Install
Install Fabric Loader for 26.4; put Fabric API and the JAR in `.minecraft/mods/`.

## Testing report
| Check | Status |
|---|---|
| Friend storage: save, reload, remove, duplicate UUID, corrupted file | Tested (plain Java 21) |
| JSON metadata files parse | Tested |
| Name-tag method signature | Checked against NeoForge 26.4 patch source, not run |
| Gradle configure, compile, JAR, launch | NOT tested |
| M key, GUI, player list, F rendering, multiplayer | NOT tested |

## Known limitations
- Offline-mode (cracked) servers derive UUIDs from names, so a renamed player is a new player there.
- The F shows only when Minecraft itself shows the name tag (not when sneaking out of sight, invisible, etc.).
- Some servers draw custom name tags with holograms; the F cannot attach to those.
- Follow each server's rules on client mods.
