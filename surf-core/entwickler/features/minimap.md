---
description: >-
  Die Minimap-API liefert die Level-IDs, die surf-core an die Minimap-Mods der
  Spieler (Xaero, JourneyMap, VoxelMap) sendet.
icon: map
---

# Minimap

Das Feature `minimap` sendet den Minimap-Mods der Spieler (Xaero, JourneyMap, VoxelMap) eine Level-ID pro Welt, damit die Mods Karten verschiedener Server und Welten auseinanderhalten. Es läuft auf **Paper** und **Minestom** und braucht `clan` und `friends` auf demselben Server. Paket: `dev.slne.surf.core.api.minimap`.

## Einstieg

```kotlin
import dev.slne.surf.core.api.minimap.SurfMinimapApi   // oder SurfCoreApi.minimap
```

## Methoden

```kotlin
fun levelId(worldKey: Key): Int?            // Level-ID der Welt, null wenn es die Welt hier nicht gibt
fun minimapLevelId(playerUuid: UUID): Int?  // zuletzt an den Spieler gesendete Level-ID, null wenn offline
```

### MinimapCapability

```kotlin
fun minimapLevelId(): Int?
```

## Events

Die Minimap-API hat keine Events.

## Beispiel

```kotlin
val overworld = SurfMinimapApi.levelId(Key.key("minecraft:overworld"))
val current = SurfCoreApi.player(uuid).minimapLevelId()
```

## Externe Links

* [GitHub – Minimap-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/minimap)
