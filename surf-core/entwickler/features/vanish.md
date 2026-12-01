---
description: >-
  Die Vanish-API zeigt, welche Spieler im Netzwerk unsichtbar sind, und meldet
  Änderungen über Events.
icon: eye-slash
---

# Vanish

Das Feature `vanish` macht Teammitglieder unsichtbar. Es läuft auf **Paper**; nur dort gibt es eine Implementierung von `SurfVanishApi` (siehe [Plattform-Matrix](../feature-apis.md#plattform-matrix)). Paket: `dev.slne.surf.core.api.vanish`.

Für die Frage „darf dieser Absender sehen, dass der Spieler online ist?“ nimm `SurfCoreApi.canSee(viewer, player)` bzw. die vanish-bewussten [Befehlsargumente](../plattform-apis.md#befehlsargumente); sie funktionieren auf allen Plattformen.

## Einstieg

```kotlin
import dev.slne.surf.core.api.vanish.SurfVanishApi   // oder SurfCoreApi.vanish

val vanished = SurfCoreApi.player(uuid).isVanished   // VanishCapability
```

## Methoden

```kotlin
fun isVanished(uuid: UUID): Boolean           // irgendwo im Netzwerk vanished
fun vanishedPlayers(): ObjectSet<UUID>        // alle vanished Spieler im Netzwerk
fun onlineVanishedPlayers(): ObjectSet<UUID>  // vanished Spieler, die auf diesem Server online sind
```

### VanishCapability

```kotlin
val isVanished: Boolean
```

## Events

Beide Events erben von `SurfSyncEvent` aus surf-api und werden auf dem Server gefeuert, auf dem sich der Zustand geändert hat:

| Event | Wann |
| --- | --- |
| `PlayerVanishEvent(playerUuid)` | nachdem der Spieler unsichtbar geworden ist |
| `PlayerReappearEvent(playerUuid)` | nachdem der Spieler wieder sichtbar ist |

```kotlin
import dev.slne.surf.api.core.event.SurfEventBus
import dev.slne.surf.api.core.event.on

SurfEventBus.on<PlayerVanishEvent> { event -> hideFromScoreboard(event.playerUuid) }
SurfEventBus.on<PlayerReappearEvent> { event -> showOnScoreboard(event.playerUuid) }
```

## Beispiel

```kotlin
val visibleCount = Bukkit.getOnlinePlayers().count { !it.surfPlayer.isVanished }
```

## Externe Links

* [GitHub – Vanish-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/vanish)
