---
description: >-
  SurfPlayer ist die netzwerkweite Spieler-Repräsentation von surf-core und
  enthält Informationen zu Online-Status, aktuellem Server und Metadaten.
icon: user-astronaut
---

# SurfPlayer

`SurfPlayer` (`dev.slne.surf.core.api.player.SurfPlayer`) ist das zentrale Spielerobjekt im Surf-Netzwerk. Es ist nicht an eine bestimmte Plattform gebunden und kann auf Paper-, Minestom- und Velocity-Servern verwendet werden.

Seit surf-core 3.0.0 ist `SurfPlayer` eine Value-Class um die UUID des Spielers: Sie kann jederzeit kostenlos erzeugt werden, hält keinen Zustand und wird nie gecacht. Online- und Offline-Spieler sind derselbe Typ. Alle Daten werden erst beim Abfragen über die Capabilities gelesen. `SurfPlayer` ersetzt auch den früheren `SurfCommunityPlayer` von surf-player und implementiert alle Feature-Capabilities (Chat, Clan, Freunde, Einstellungen, Vanish, …).

## Spieler abrufen

```kotlin
// Online oder offline
val player: SurfPlayer = SurfCoreApi.player(uuid)   // oder SurfPlayer(uuid)

// Nur online
val online: SurfPlayer? = SurfCoreApi.player(uuid).takeIf { it.isOnline }
val byName: SurfPlayer? = SurfCoreApi.onlinePlayer("Notch")

// Beliebiger Spieler nach Name (suspend)
val offline: SurfPlayer? = SurfCoreApi.player("Notch")
```

## Online-Status (PresenceCapability)

Diese Eigenschaften werden ohne Suspend aus der netzwerkweiten Session-Map gelesen. Solange der Spieler offline ist, sind sie `null` bzw. `false`.

| Eigenschaft      | Typ                | Beschreibung                                                       |
| ---------------- | ------------------ | ------------------------------------------------------------------ |
| `uuid`           | `UUID`             | Eindeutige Spieler-UUID                                            |
| `isOnline`       | `Boolean`          | Ob der Spieler mit dem Netzwerk verbunden ist (ignoriert Vanish)   |
| `name`           | `String?`          | Name, mit dem der Spieler verbunden ist                            |
| `currentServer`  | `SurfServer?`      | Backend-Server, auf dem der Spieler aktuell ist                    |
| `currentProxy`   | `SurfProxyServer?` | Proxy, über den der Spieler verbunden ist                          |
| `connectedSince` | `OffsetDateTime?`  | Seit wann der Spieler verbunden ist                                |

Den Servernamen erhältst du über `player.currentServer?.name` (früher `currentServerName`).

### Nachricht senden

```kotlin
fun sendText(text: Component)
```

Sendet eine Nachricht an den Spieler, egal auf welchem Server er ist. Mit `player.sendText { … }` (`dev.slne.surf.core.api.player.sendText`) baust du die Nachricht direkt im Component-Builder.

### Spieler weiterleiten

```kotlin
suspend fun send(server: SurfServer): SurfServerConnectResult
suspend fun send(proxy: SurfProxyServer): SurfProxyServerConnectionResult
```

Ersetzt `sendAwaiting(...)` und `SurfCoreApi.sendPlayerAwaiting(...)`.

```kotlin
val lobby = SurfCoreApi.getServerWithLeastPlayers("lobby") ?: return
surfPlayer.send(lobby)
```

## Gespeicherte Daten (HistoryCapability)

Diese Daten speichert der Microservice; jeder Aufruf ist eine Suspend-Funktion.

```kotlin
suspend fun firstSeen(): OffsetDateTime?      // erster Login, null wenn nie beigetreten
suspend fun lastSeen(): OffsetDateTime?       // jetzt, falls online, sonst letzter Logout
suspend fun lastKnownName(): String?          // aktueller oder letzter bekannter Name
suspend fun nameHistory(): NameHistory
suspend fun ipHistory(): IpAddressHistory
suspend fun textureHistory(): TextureHistory
```

{% hint style="warning" %}
Die früheren Felder `lastKnownName`, `username`, `firstSeen`, `lastSeen`, `currentServerName` und `currentProxyName` gibt es nicht mehr. `lastKnownIpAddress`, `transferred` und `connectionSessionId` sind intern. `isOnline()` ist jetzt die Eigenschaft `isOnline`.
{% endhint %}

## Plattform-Hilfen

{% tabs %}
{% tab title="Paper" %}
```kotlin
import dev.slne.surf.core.api.paper.util.bukkitPlayer
import dev.slne.surf.core.api.paper.util.surfPlayer

val surfPlayer: SurfPlayer = player.surfPlayer   // früher player.toSurfPlayer()
val bukkit: Player? = surfPlayer.bukkitPlayer      // null, wenn nicht auf diesem Server
```
{% endtab %}

{% tab title="Velocity" %}
```kotlin
import dev.slne.surf.core.api.velocity.util.surfPlayer
import dev.slne.surf.core.api.velocity.util.velocityPlayer

val surfPlayer: SurfPlayer = player.surfPlayer
val velocity: Player? = surfPlayer.velocityPlayer
```
{% endtab %}

{% tab title="Minestom" %}
```kotlin
import dev.slne.surf.core.api.minestom.util.minestomPlayer
import dev.slne.surf.core.api.minestom.util.surfPlayer

val surfPlayer: SurfPlayer = player.surfPlayer
val minestom: Player? = surfPlayer.minestomPlayer
```
{% endtab %}
{% endtabs %}

## Befehlsargumente

Im Paket `dev.slne.surf.core.api.<plattform>.command.argument` gibt es zwei Argumente für Spieler:

| Argument                          | Ergebnis                  | Beschreibung                                                                 |
| --------------------------------- | ------------------------- | ---------------------------------------------------------------------------- |
| `playerArgument("player")`        | `SurfPlayer`              | Ein im Netzwerk online Spieler; vanished Spieler nur, wenn der Absender sie sehen darf |
| `offlinePlayerArgument("player")` | `Deferred<SurfPlayer?>`   | Ein beliebiger bekannter Spieler; ein vanished Spieler erscheint wie offline |

Sie ersetzen `surfPlayerArgument` und `surfOfflinePlayerArgument`.

## Externe Links

* [GitHub – SurfPlayer.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/player/SurfPlayer.kt)
* [GitHub – PresenceCapability.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/player/PresenceCapability.kt)
* [GitHub – HistoryCapability.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/player/HistoryCapability.kt)
