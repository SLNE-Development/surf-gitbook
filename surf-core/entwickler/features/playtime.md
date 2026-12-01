---
description: >-
  Die Spielzeit-API von surf-core: Sitzungen, Gesamtspielzeit pro Server und
  Kategorie, Login-Streaks und AFK-Status.
icon: hourglass-half
---

# Spielzeit

Das Feature `playtime` zeichnet die Spielzeit pro Server-Sitzung auf, führt Login-Streaks und erkennt AFK-Spieler. Es läuft auf **Paper** und **Minestom**. Paket: `dev.slne.surf.core.api.playtime`.

Alle Zeitangaben sind **Sekunden**. Die Zeiten der Sitzungen (`LocalDateTime`) verwenden die lokale Uhr des Servers.

## Einstieg

```kotlin
import dev.slne.surf.core.api.playtime.SurfPlaytimeApi   // oder SurfCoreApi.playtime

val seconds = SurfCoreApi.player(uuid).totalPlaytime()   // PlaytimeCapability
```

## SurfPlaytimeApi

```kotlin
fun getCurrentPlaytimeSession(playerUuid: UUID): PlaytimeSession?   // laufende Sitzung auf diesem Server
fun isPlayerAfk(playerUuid: UUID): Boolean                          // AFK auf diesem Server

suspend fun getTotalPlaytime(playerUuid: UUID): Long
suspend fun getPlaytimeByServer(playerUuid: UUID, server: String): Long
suspend fun getPlaytimeByCategory(playerUuid: UUID, category: String): Long
suspend fun getAllPlaytimeSessions(playerUuid: UUID): ObjectSet<PlaytimeSession>
suspend fun getPlaytimePerPlayer(filter: PlaytimeFilter): Object2LongMap<UUID>
suspend fun getLoginStreak(playerUuid: UUID): PlaytimeStreak?
```

Die Summen enthalten die laufende Sitzung. `getPlaytimePerPlayer` summiert dagegen nur gespeicherte Spielzeit: Laufende Sitzungen zählen, soweit sie schon gespeichert wurden (regelmäßig und beim Verlassen eines Servers). Gezählt wird nur der Teil einer Sitzung im Zeitfenster des Filters; Spieler ohne passende Spielzeit fehlen in der Map.

### PlaytimeCapability

```kotlin
val isAfk: Boolean
fun playtimeSession(): PlaytimeSession?
suspend fun totalPlaytime(): Long
suspend fun playtimeOnServer(server: String): Long
suspend fun playtimeInCategory(category: String): Long
suspend fun playtimeSessions(): ObjectSet<PlaytimeSession>
suspend fun loginStreak(): PlaytimeStreak?
```

### Typen

| Typ | Felder |
| --- | --- |
| `PlaytimeSession` | `playerUuid`, `sessionId`, `server`, `category`, `startTime`, `endTime`, `durationSeconds` |
| `PlaytimeStreak` | `playerUuid`, `currentLoginStreak`, `longestLoginStreak`, `lastLoginDate` |
| `PlaytimeFilter` | `from` (inklusive), `to` (exklusiv), optional `servers`, `categories`, `players` |

Bei `PlaytimeFilter` heißt `null` „keine Einschränkung“, eine leere Menge passt auf nichts. `from` muss vor `to` liegen.

## Events

```kotlin
class AfkStateChangeEvent(val playerUuid: UUID, val isAfk: Boolean) : SurfSyncEvent()
```

Wird auf dem Server des Spielers gefeuert, nachdem sich sein AFK-Status geändert hat. Auf Paper läuft es auf dem Global-Region-Thread: Listener dürfen globalen Serverzustand anfassen, für den Spieler selbst müssen sie auf seinen Entity-Scheduler wechseln. Auf Minestom läuft es direkt im Tick des Spielers.

```kotlin
SurfEventBus.on<AfkStateChangeEvent> { event ->
    if (event.isAfk) logger.info("${event.playerUuid} ist AFK")
}
```

## Beispiel

```kotlin
val lastWeek = PlaytimeFilter(
    from = LocalDateTime.now().minusDays(7),
    to = LocalDateTime.now(),
    categories = setOf("survival"),
)
val top = SurfPlaytimeApi.getPlaytimePerPlayer(lastWeek)
    .object2LongEntrySet()
    .sortedByDescending { it.longValue }
    .take(10)
```

## Externe Links

* [GitHub – Spielzeit-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/playtime)
