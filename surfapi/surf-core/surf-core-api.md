---
description: >-
  SurfCoreApi ist die zentrale Schnittstelle für netzwerkweite Spieler-
  und Serververwaltung sowie das plattformübergreifende Event-System.
icon: network-wired
---

# SurfCoreApi

`SurfCoreApi` bietet Zugriff auf alle Spieler des Netzwerks (online wie offline), Server-Metadaten, ein einfaches Event-System und alle Feature-APIs von surf-core. Die API ist auf **allen Plattformen** (Paper, Minestom und Velocity) verfügbar.

## Zugriff

```kotlin
import dev.slne.surf.core.api.SurfCoreApi

val players = SurfCoreApi.onlinePlayers()
```

{% hint style="info" %}
Seit surf-core 3.0.0 liegt `SurfCoreApi` im Paket `dev.slne.surf.core.api` (früher `dev.slne.surf.core.api.common`). Die anderen Pakete haben ebenfalls kein `.common` mehr, z. B. `dev.slne.surf.core.api.player.SurfPlayer`. Die plattformspezifischen Pakete `dev.slne.surf.core.api.paper|velocity|minestom` bleiben gleich.
{% endhint %}

---

## Spielerverwaltung

### Spieler nach UUID

```kotlin
fun player(uuid: UUID): SurfPlayer
```

Gibt den [`SurfPlayer`](surf-player.md) mit dieser UUID zurück, egal ob er online ist oder nicht. Der Aufruf ist kostenlos: Es wird nichts geladen, bis du Daten abfragst. Ob der Spieler online ist, prüfst du mit `isOnline`:

```kotlin
val player = SurfCoreApi.player(uuid).takeIf { it.isOnline } ?: return
```

### Spieler nach Name

```kotlin
fun onlinePlayer(name: String): SurfPlayer?
suspend fun player(name: String): SurfPlayer?
```

`onlinePlayer` gibt einen Spieler zurück, der gerade im Netzwerk online ist, oder `null`. `player(name)` sucht zuerst unter den Online-Spielern, dann in den gespeicherten Spielerdaten (letzter Name, mit dem ein Spieler beigetreten ist) und zuletzt bei Mojang. Groß- und Kleinschreibung wird ignoriert.

{% hint style="warning" %}
`player(name)` ist eine Suspend-Funktion und muss aus einem Coroutine-Kontext aufgerufen werden.
{% endhint %}

### Alle Online-Spieler abrufen

```kotlin
fun onlinePlayers(): List<SurfPlayer>
fun onlinePlayers(viewer: PlayerViewer): List<SurfPlayer>
```

Gibt alle aktuell im Netzwerk eingeloggten Spieler zurück, vanished Spieler eingeschlossen. Die Variante mit `viewer` lässt Spieler weg, die der Betrachter nicht sehen darf (Vanish).

### Sichtbarkeit prüfen

```kotlin
fun canSee(viewer: PlayerViewer, player: SurfPlayer): Boolean
```

Gibt an, ob `viewer` erfahren darf, dass `player` online ist. Einen `PlayerViewer` erhältst du über `CommandSender.asPlayerViewer()` (Paper und Minestom) bzw. `CommandSource.asPlayerViewer()` (Velocity). Ersetzt die früheren `CorePlayerStatusAccess` und `PlayerAccessHandler`.

### Bekannte Spielernamen

```kotlin
fun knownPlayerNames(prefix: String, limit: Int = Int.MAX_VALUE): List<String>
```

Gibt die Namen bekannter Spieler (online oder offline) zurück, die mit `prefix` beginnen. Die Namen kommen aus einem Cache, der alle paar Minuten aktualisiert wird; der Aufruf ist synchron. Nützlich für Autovervollständigung.

---

## Serververwaltung

### Aktuellen Server abfragen

```kotlin
fun getCurrentServerName(): String
fun getCurrentServerCategory(): String
fun getCurrentServerDisplayName(): String
fun getCurrentServer(): SurfServer
fun getCurrentProxy(): SurfProxyServer
val isStandalone: Boolean
```

`isStandalone` ist `true`, wenn der Server ohne Proxy läuft. Netzwerkaktionen, die den Proxy brauchen (Serverwechsel, Transfer), werden dann abgelehnt.

### Server nach Name oder Kategorie

```kotlin
fun getServerByName(name: String): SurfServer?
fun getCommonServerByName(name: String): CommonSurfServer?
fun getProxyServerByName(name: String): SurfProxyServer?
fun getServerByCategory(category: String): ObjectSet<SurfServer>
fun getServerWithLeastPlayers(category: String): SurfServer?
```

`getServerWithLeastPlayers` eignet sich zum Lastausgleich, z. B. um Spieler auf den am wenigsten besetzten Lobby-Server zu schicken.

### Alle Server abrufen

```kotlin
fun getServers(): ObjectSet<SurfServer>
fun getProxies(): ObjectSet<SurfProxyServer>
fun getCommonServers(): ObjectSet<CommonSurfServer>
```

---

## Spieler weiterleiten

Spieler werden direkt über den [`SurfPlayer`](surf-player.md) weitergeleitet:

```kotlin
suspend fun SurfPlayer.send(server: SurfServer): SurfServerConnectResult
suspend fun SurfPlayer.send(proxy: SurfProxyServer): SurfProxyServerConnectionResult
```

```kotlin
val server = SurfCoreApi.getServerWithLeastPlayers("lobby") ?: return
val result = SurfCoreApi.player(uuid).send(server)
```

{% hint style="warning" %}
Diese Methoden sind Suspend-Funktionen. `SurfCoreApi.sendPlayerAwaiting(...)` gibt es nicht mehr. Läuft der Server ohne Proxy, ist der Status `NO_PROXY`.
{% endhint %}

### Nachricht netzwerkweit senden

```kotlin
fun SurfPlayer.sendText(text: Component)
```

Sendet eine Nachricht an einen Spieler – unabhängig davon, auf welchem Server er sich befindet. Die Übertragung erfolgt über Redis. Ist der Spieler offline, passiert nichts. Mit `player.sendText { … }` kannst du die Nachricht direkt im Component-Builder bauen. `SurfCoreApi.sendText(player, text)` gibt es nicht mehr.

---

## Event-System

surf-core stellt ein plattformübergreifendes Event-System zur Verfügung (Paket `dev.slne.surf.core.api.event`):

### Listener registrieren

```kotlin
fun registerListener(listener: Any)
```

### Event feuern

```kotlin
fun fireEvent(event: SurfEvent)
```

### Direkt auf ein Event subscriben

```kotlin
fun subscribe(eventClass: KClass<out SurfEvent>, handler: (SurfEvent) -> Unit)
```

Mit der Erweiterung `subscribe<T>` aus `dev.slne.surf.core.api.util` entfällt der Cast:

```kotlin
SurfCoreApi.subscribe<SurfPlayerConnectEvent> { event ->
    println("${event.name} hat das Netzwerk betreten")
}
```

| Event                       | Beschreibung                                                                 |
| --------------------------- | ---------------------------------------------------------------------------- |
| `SurfPlayerConnectEvent`    | Ein Spieler hat das Netzwerk betreten (`player`, `name`)                     |
| `SurfPlayerDisconnectEvent` | Ein Spieler hat das Netzwerk verlassen (`player`, `name`, `lastServer`)      |
| `SurfServerStartEvent`      | Ein Server startet (`serverName`)                                            |
| `SurfServerOnlineEvent`     | Ein Server ist online (`serverName`)                                         |
| `SurfServerStoppingEvent`   | Ein Server fährt herunter (`serverName`)                                     |

---

## Feature-APIs

Alle Features von surf-core (früher surf-player) sind auch über `SurfCoreApi` erreichbar. Jede Eigenschaft liefert dasselbe Objekt wie das Companion der jeweiligen API:

| Eigenschaft                   | API                     |
| ----------------------------- | ----------------------- |
| `SurfCoreApi.chat`            | `SurfChatApi`           |
| `SurfCoreApi.clans`           | `SurfClanApi`           |
| `SurfCoreApi.connections`     | `SurfConnectionApi`     |
| `SurfCoreApi.contentCreators` | `SurfContentCreatorApi` |
| `SurfCoreApi.friends`         | `SurfFriendsApi`        |
| `SurfCoreApi.minimap`         | `SurfMinimapApi`        |
| `SurfCoreApi.nametags`        | `SurfNametagApi`        |
| `SurfCoreApi.playtime`        | `SurfPlaytimeApi`       |
| `SurfCoreApi.profile`         | `SurfProfileApi`        |
| `SurfCoreApi.queue`           | `SurfQueueApi`          |
| `SurfCoreApi.settings`        | `SurfSettingsApi`       |
| `SurfCoreApi.tab`             | `SurfTabApi`            |
| `SurfCoreApi.vanish`          | `SurfVanishApi`         |

## Externe Links

* [GitHub – SurfCoreApi.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/SurfCoreApi.kt)
* [GitHub – Migration von Befehlen, Permissions und API](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/docs/command-migration.md)
