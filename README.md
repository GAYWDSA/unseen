# Unseen – Minecraft horror mod (NeoForge 1.21.1)

## Build & run
Requires JDK 21 and Gradle 8.10+ (or open the folder in IntelliJ, which imports it).
```
gradle wrapper        # once, creates ./gradlew
./gradlew runClient   # dev client
./gradlew build       # jar in build/libs/
```
If Gradle can't find the ModDevGradle plugin or NeoForge version, bump `net.neoforged.moddev` and `neoForge.version`
in build.gradle to current releases (any NeoForge 21.1.x matches Minecraft 1.21.1).

## Test it without waiting hours (op only)
| Command | What it does |
|---|---|
| `/unseen spawn <kind> [dist]` | Spawn watcher, window_watcher, face, glass_face, shadow, false_player, photograph, visitor |
| `/unseen scan` | Report whether you are in a detected house: volume, windows, windows with a valid outside spot, roof spot |
| `/unseen window [variant]` | Force a window encounter (needs a house; windows currently in view are skipped, so turn your back first) |
| `/unseen event <name>` | Run one random event now (cave_face, footsteps, knock, ...) |
| `/unseen clear` | Remove all apparitions |

Config: `config/unseen-common.toml` (intensity, day/night/deep dark, window chance & cooldown, house range,
audio, max active, progression, vanish sensitivity, windowWatcherVanishesInstantly).

## Design notes
* Disappearance = plain `Entity.discard()`: no particles, sound, animation, or death state. Server-side, so multiplayer-correct.
* Seen-detection uses view-cone + a raycast with VISUAL shapes, so glass/panes do not block sight (you can see through windows).
* Apparitions are `noSave()`: never written to disk, cannot persist or corrupt a world.
* House detection: flood fill of non-collision cells from the player; rejects anything open to sky / leaking / too big / mostly natural walls.
  Cached per player; marked dirty by block break/place events near the house; rescans throttled to every 10 s.
* Window sides: glass is only a window if an interior cell touches it; the interior->glass direction IS "outward".
  Spawn spots are walked outward from the glass through empty, non-interior, daylit cells.
