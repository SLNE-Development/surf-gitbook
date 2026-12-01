---
description: >-
  SurfCoreApi ist der zentrale Einstiegspunkt von surf-core für Spieler, Server,
  Netzwerk-Events und alle Feature-APIs.
icon: network-wired
---

# SurfCoreApi

`SurfCoreApi` (`dev.slne.surf.core.api.SurfCoreApi`) bietet Zugriff auf alle Spieler des Netzwerks (online wie offline), die Server und Proxies, ein netzwerkweites Event-System und alle Feature-APIs. Die API ist auf **allen Plattformen** (Paper, Minestom und Velocity) verfügbar.

## Zugriff

Das Companion-Objekt implementiert die API selbst, du rufst sie also direkt auf:

```kotlin
import dev.slne.surf.core.api.SurfCoreApi

val players = SurfCoreApi.onlinePlayers()
```

`SurfCoreApi.INSTANCE` brauchst du nur, wenn du die API als Objekt weitergeben willst.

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

`onlinePlayer` gibt einen Spieler zurück, der gerade im Netzwerk online ist, oder `null`. `player(name)` sucht zuerst unter den Online-Spielern, dann in den gespeicherten Spielerdaten (letzter Name, mit dem ein Spieler beigetreten ist) und zuletzt bei Mojang; `null`, wenn niemand den Namen kennt. Groß- und Kleinschreibung wird in beiden Fällen ignoriert.

{% hint style="warning" %}
`player(name)` ist eine Suspend-Funktion und muss aus einem Coroutine-Kontext aufgerufen werden. `onlinePlayer(name)` berücksichtigt kein Vanish; für Eingaben von Spielern nimm die [Befehlsargumente](plattform-apis.md#befehlsargumente) oder prüfe mit `canSee`.
{% endhint %}

### Alle Online-Spieler abrufen

```kotlin
fun onlinePlayers(): List<SurfPlayer>
fun onlinePlayers(viewer: PlayerViewer): List<SurfPlayer>
```

Gibt alle aktuell im Netzwerk verbundenen Spieler zurück, vanished Spieler eingeschlossen. Die Variante mit `viewer` lässt Spieler weg, die der Betrachter nicht sehen darf.

### Sichtbarkeit prüfen

```kotlin
fun canSee(viewer: PlayerViewer, player: SurfPlayer): Boolean
```

Gibt an, ob `viewer` erfahren darf, dass `player` online ist: immer, außer `player` ist vanished und `viewer` ist weder der Spieler selbst, noch hat er die Bypass-Permission oder eine ausreichend hohe Vanish-Priorität. Einen `PlayerViewer` erhältst du über `asPlayerViewer()` (siehe [Plattform-APIs](plattform-apis.md#playerviewer)); für die Konsole gibt es `PlayerViewer.CONSOLE`, die alle sieht.

### Bekannte Spielernamen

```kotlin
fun knownPlayerNames(prefix: String, limit: Int = Int.MAX_VALUE): List<String>
```

Gibt die Namen bekannter Spieler (online oder offline) zurück, die mit `prefix` beginnen (ohne Beachtung der Groß- und Kleinschreibung). Die Namen kommen aus einem Cache, der alle paar Minuten aktualisiert wird; der Aufruf suspendiert nie. Gedacht für Vorschläge in der Autovervollständigung.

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

`getCurrentServer()` funktioniert nur auf einem Backend-Server, `getCurrentProxy()` nur auf einem Proxy; auf der jeweils anderen Plattform werfen sie eine `IllegalStateException`. `CommonSurfServer.current()` liefert in beiden Fällen den aktuellen Server.

`isStandalone` ist `true`, wenn der Server ohne Proxy läuft (`standalone: true` in der `config.yml` von surf-core-paper). Netzwerkaktionen, die den Proxy brauchen (Serverwechsel, Transfer, `/send`), werden dann abgelehnt.

### Server nach Name oder Kategorie

```kotlin
fun getServerByName(name: String): SurfServer?
fun getCommonServerByName(name: String): CommonSurfServer?
fun getProxyServerByName(name: String): SurfProxyServer?
fun getServerByCategory(category: String): ObjectSet<SurfServer>
fun getServerWithLeastPlayers(category: String): SurfServer?
```

`getCommonServerByName` sucht zuerst unter den Backend-Servern, dann unter den Proxies. `getServerWithLeastPlayers` eignet sich zum Lastausgleich, z. B. um Spieler auf den am wenigsten besetzten Lobby-Server zu schicken.

### Alle Server abrufen

```kotlin
fun getServers(): ObjectSet<SurfServer>
fun getProxies(): ObjectSet<SurfProxyServer>
fun getCommonServers(): ObjectSet<CommonSurfServer>
```

Die Servertypen sind auf der Seite [Server](features/server.md) beschrieben.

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
if (!result.isSuccessful()) {
    // result.status, z. B. SERVER_NOT_FOUND oder NO_PROXY
}
```

{% hint style="warning" %}
Diese Methoden sind Suspend-Funktionen und warten auf das Ergebnis. Läuft der Server ohne Proxy, ist der Status `NO_PROXY`.
{% endhint %}

### Nachricht netzwerkweit senden

```kotlin
fun SurfPlayer.sendText(text: Component)
```

Sendet eine Nachricht an einen Spieler – unabhängig davon, auf welchem Server er sich befindet. Die Übertragung erfolgt über Redis. Ist der Spieler offline, passiert nichts. Mit `player.sendText { … }` (`dev.slne.surf.core.api.player.sendText`) baust du die Nachricht direkt im Component-Builder.

---

## Texte

```kotlin
fun translate(audience: Audience, key: String, vararg placeholders: Pair<String, Any?>): Component
```

Rendert einen Text von surf-core (z. B. `common.command.player-not-found`) in der Sprache von `audience`. Die Befehlsargumente der Plattform-APIs nutzen das, damit ihre Fehlermeldungen wie die von surf-core aussehen. Eigene Übersetzungen sind unter [Übersetzungen](uebersetzungen.md) beschrieben.

---

## Event-System

surf-core hat ein eigenes, netzwerkweites Event-System (Paket `dev.slne.surf.core.api.event`). Ein gefeuertes Event wird über Redis an **alle** Server und Proxies verteilt und dort an die registrierten Handler übergeben.

```kotlin
fun registerListener(listener: Any)
fun subscribe(eventClass: KClass<out SurfEvent>, handler: (SurfEvent) -> Unit)
fun fireEvent(event: SurfEvent)
```

### Listener registrieren

`registerListener` registriert alle Methoden von `listener`, die mit `dev.slne.surf.core.api.event.SurfEventHandler` annotiert sind und genau einen Event-Parameter haben:

```kotlin
import dev.slne.surf.core.api.event.SurfEventHandler
import dev.slne.surf.core.api.event.SurfPlayerDisconnectEvent

object NetworkListener {
    @SurfEventHandler
    fun onDisconnect(event: SurfPlayerDisconnectEvent) {
        println("${event.name} hat das Netzwerk verlassen (zuletzt auf ${event.lastServer})")
    }
}

SurfCoreApi.registerListener(NetworkListener)
```

{% hint style="warning" %}
Das ist nicht die gleichnamige Annotation `dev.slne.surf.api.core.event.SurfEventHandler` aus surf-api. Die surf-api-Annotation gilt für den `SurfEventBus` von surf-api, über den die Feature-Events (z. B. `PlayerVanishEvent`) laufen.
{% endhint %}

### Direkt auf ein Event subscriben

Mit der Erweiterung `subscribe<T>` aus `dev.slne.surf.core.api.util` entfällt der Cast:

```kotlin
import dev.slne.surf.core.api.util.subscribe

SurfCoreApi.subscribe<SurfPlayerConnectEvent> { event ->
    println("${event.name} hat das Netzwerk betreten")
}
```

{% hint style="info" %}
Handler werden nur für die **genaue** Event-Klasse aufgerufen. Ein Handler für `SurfPlayerEvent` erhält also weder `SurfPlayerConnectEvent` noch `SurfPlayerDisconnectEvent`.
{% endhint %}

### Events

`SurfEvent` ist ein sealed Interface; Plugins können keine eigenen Event-Klassen hinzufügen.

| Event | Felder | Beschreibung |
| --- | --- | --- |
| `SurfPlayerConnectEvent` | `player`, `name` | Ein Spieler hat das Netzwerk betreten (einmal pro Join, auf jedem Server). Seine Session ist schon registriert, `player.isOnline` ist `true`. |
| `SurfPlayerDisconnectEvent` | `player`, `name`, `lastServer` | Ein Spieler hat das Netzwerk verlassen. Die Session kann schon entfernt sein, daher steht der Name im Event. |
| `SurfServerStartEvent` | `serverName` | Ein Server startet. |
| `SurfServerOnlineEvent` | `serverName` | Ein Server ist online. |
| `SurfServerStoppingEvent` | `serverName` | Ein Server fährt herunter. |

---

## Feature-APIs

Alle Features von surf-core sind auch über `SurfCoreApi` erreichbar. Jede Eigenschaft liefert dasselbe Objekt wie das Companion der jeweiligen API:

| Eigenschaft | API | Seite |
| --- | --- | --- |
| `SurfCoreApi.chat` | `SurfChatApi` | [Chat](features/chat.md) |
| `SurfCoreApi.clans` | `SurfClanApi` | [Clans](features/clan.md) |
| `SurfCoreApi.connections` | `SurfConnectionApi` | [Verknüpfte Konten](features/connection.md) |
| `SurfCoreApi.contentCreators` | `SurfContentCreatorApi` | [Content Creator](features/contentcreator.md) |
| `SurfCoreApi.friends` | `SurfFriendsApi` | [Freunde](features/friends.md) |
| `SurfCoreApi.minimap` | `SurfMinimapApi` | [Minimap](features/minimap.md) |
| `SurfCoreApi.nametags` | `SurfNametagApi` | [Nametags](features/nametag.md) |
| `SurfCoreApi.playtime` | `SurfPlaytimeApi` | [Spielzeit](features/playtime.md) |
| `SurfCoreApi.profile` | `SurfProfileApi` | [Profil](features/profile.md) |
| `SurfCoreApi.queue` | `SurfQueueApi` | [Queue](features/queue.md) |
| `SurfCoreApi.settings` | `SurfSettingsApi` | [Einstellungen](features/settings/README.md) |
| `SurfCoreApi.tab` | `SurfTabApi` | [Tab-Liste](features/tab.md) |
| `SurfCoreApi.vanish` | `SurfVanishApi` | [Vanish](features/vanish.md) |

Auf welchen Plattformen welche API läuft, zeigt die [Plattform-Matrix](feature-apis.md#plattform-matrix).

## Externe Links

* [GitHub – SurfCoreApi.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/SurfCoreApi.kt)
* [GitHub – Events](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/event)
