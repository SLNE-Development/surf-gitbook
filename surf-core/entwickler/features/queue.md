---
description: >-
  Die Queue-API von surf-core: Warteschlangen für Server, Spieler einreihen,
  Positionen abfragen, Queues pausieren.
icon: people-line
---

# Queue

Das Feature `queue` verwaltet pro Server eine Warteschlange von Spielern, die auf ihn wollen. Die Queues liegen in Redis und sind netzwerkweit gleich. Das Feature läuft auf **Paper, Minestom und Velocity**. Paket: `dev.slne.surf.core.api.queue`.

## Einstieg

```kotlin
import dev.slne.surf.core.api.queue.SurfQueueApi   // oder SurfCoreApi.queue

val queue = SurfQueueApi.queue("survival")
SurfCoreApi.player(uuid).enqueue("survival")       // QueueCapability
```

## SurfQueueApi

```kotlin
fun queue(serverName: String): SurfQueue
fun queue(server: SurfServer): SurfQueue
var availableSlotsProvider: SurfQueueAvailableSlotsProvider
```

Jeder Server hat genau eine Queue; sie wird beim ersten Zugriff angelegt.

`availableSlotsProvider` bestimmt, wie viele Spieler gerade auf einen Server geschickt werden dürfen. Game-Server nutzen ihn, um zu entscheiden, wie viele wartende Spieler sie übernehmen. Du kannst ihn durch eine eigene Implementierung ersetzen:

```kotlin
interface SurfQueueAvailableSlotsProvider {
    suspend fun getAvailableSlots(server: SurfServer): Int
}
```

## SurfQueue

Alle Operationen sind `suspend` und aus jedem Coroutine-Kontext aufrufbar.

```kotlin
val serverName: String
fun server(): SurfServer?

suspend fun enqueue(uuid: UUID): Boolean                 // Priorität aus LuckPerms
suspend fun enqueue(uuid: UUID, priority: Int): Boolean  // zu hohe Prioritäten werden gekappt
suspend fun dequeue(uuid: UUID): Boolean
suspend fun isQueued(uuid: UUID): Boolean
suspend fun getPosition(uuid: UUID): Int?                // 0-basiert, null wenn nicht in der Queue
suspend fun size(): Int
suspend fun isPaused(): Boolean
suspend fun pause()
suspend fun resume()
suspend fun getAllUuidsOrderedByPosition(): ObjectList<UUID>   // Position 1 zuerst
```

`enqueue` gibt `true` zurück, wenn der Spieler neu eingereiht wurde, `false`, wenn er schon wartete. `dequeue` gibt `true` zurück, wenn er entfernt wurde. Eine pausierte Queue schickt keine Spieler weiter.

`getAllUuidsWithPosition()` (1-basierte Positionen) ist `@Deprecated`; nimm `getAllUuidsOrderedByPosition()`.

### QueueCapability

```kotlin
suspend fun enqueue(serverName: String): Boolean
suspend fun enqueue(serverName: String, priority: Int): Boolean
suspend fun dequeue(serverName: String): Boolean
suspend fun isQueued(serverName: String): Boolean
suspend fun queuePosition(serverName: String): Int?   // 0-basiert
```

## Events

Die Queue-API hat keine Events.

## Beispiel

```kotlin
val player = SurfCoreApi.player(uuid)

if (player.enqueue("survival")) {
    val position = player.queuePosition("survival") ?: return
    player.sendText { text("Du bist auf Platz "); variableValue((position + 1).toString()) }
}

SurfQueueApi.queue("survival").pause()
```

{% hint style="info" %}
Ob ein Spieler nach einem Reconnect automatisch wieder eingereiht wird, steuert die Einstellung `SettingKeys.AUTO_QUEUE_AFTER_RECONNECT`.
{% endhint %}

## Externe Links

* [GitHub – Queue-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/queue)
