---
description: >-
  Die Content-Creator-API zeigt, welche Spieler einen Streaming-Kanal verknüpft
  haben und ob sie gerade live sind.
icon: video
---

# Content Creator

Das Feature `contentcreator` kennt die Streaming-Kanäle der Spieler (aktuell Twitch) und deren Live-Status. Es läuft auf **Paper** und **Minestom**. Paket: `dev.slne.surf.core.api.contentcreator`.

## Einstieg

```kotlin
import dev.slne.surf.core.api.contentcreator.SurfContentCreatorApi   // oder SurfCoreApi.contentCreators

val live = SurfCoreApi.player(uuid).isLive   // ContentCreatorCapability
```

## Methoden

```kotlin
fun contentCreator(playerUuid: UUID): ContentCreator?
fun isLive(playerUuid: UUID): Boolean
fun liveTag(playerUuid: UUID, space: Boolean = true): Component
fun registerStateChangeListener(listener: StateChangeListener)
```

- `contentCreator` ist `null`, wenn der Spieler nicht auf diesem Server ist oder keinen Streaming-Kanal verknüpft hat.
- `isLive` ist `true`, wenn der Spieler auf irgendeiner Plattform live ist.
- `liveTag` rendert das Live-Tag, oder eine leere Komponente, wenn der Spieler nicht live ist. Mit `space = true` steht ein Leerzeichen davor.

### ContentCreatorCapability

```kotlin
fun contentCreator(): ContentCreator?
val isLive: Boolean
fun liveTag(space: Boolean = true): Component
```

### Typen

| Typ | Inhalt |
| --- | --- |
| `ContentCreator` | `minecraftUuid`, `getStreamingPlatform(type: PlatformType): StreamingPlatform?` |
| `StreamingPlatform` | `name` (z. B. Kanalname), `type: PlatformType`, `state: PlatformState` |
| `PlatformType` | `TWITCH` |
| `PlatformState` | `ONLINE`, `OFFLINE`, `UNKNOWN` |

## Listener

```kotlin
fun interface StateChangeListener {
    fun onStateChanged(playerUuid: UUID, streamingPlatform: StreamingPlatform, newState: PlatformState)
}
```

Wird aufgerufen, wenn sich der Status eines Streaming-Kanals ändert (z. B. der Creator geht live).

## Beispiel

```kotlin
SurfContentCreatorApi.registerStateChangeListener { playerUuid, platform, state ->
    if (state == PlatformState.ONLINE) {
        logger.info("${platform.name} ist jetzt live auf ${platform.type}")
    }
}

val player = SurfCoreApi.player(uuid)
val name = buildText { append(player.liveTag(space = false)); text(" Steve") }
```

## Externe Links

* [GitHub – Content-Creator-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/contentcreator)
