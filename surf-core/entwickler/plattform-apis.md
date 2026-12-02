---
description: >-
  Hilfsfunktionen und CommandAPI-Argumente aus surf-core-api-paper, -velocity und
  -minestom.
icon: layer-group
---

# Plattform-APIs

Neben der gemeinsamen API (`surf-core-api-common`) gibt es je Plattform ein kleines Modul: `surf-core-api-paper`, `surf-core-api-velocity` und `surf-core-api-minestom`. Sie enthalten Umwandlungen zwischen Plattform-Spielern und [`SurfPlayer`](surf-player.md), den `PlayerViewer` für Vanish-Prüfungen und Befehlsargumente für CommandAPI. Du bindest sie über den Version-Catalog deines Projekts ein, z. B. `compileOnly(libs.surf.core.api.paper)` (siehe [Einstieg](README.md#installation)).

## Spieler umwandeln

{% tabs %}
{% tab title="Paper" %}
```kotlin
import dev.slne.surf.core.api.paper.util.bukkitPlayer
import dev.slne.surf.core.api.paper.util.surfPlayer

val surfPlayer: SurfPlayer = player.surfPlayer       // Player → SurfPlayer, schlägt nie fehl
val fromEvent: SurfPlayer = playerEvent.surfPlayer   // jedes Bukkit-PlayerEvent
val bukkit: Player? = surfPlayer.bukkitPlayer        // null, wenn nicht auf diesem Server
```
{% endtab %}

{% tab title="Velocity" %}
```kotlin
import dev.slne.surf.core.api.velocity.util.surfPlayer
import dev.slne.surf.core.api.velocity.util.velocityPlayer

val surfPlayer: SurfPlayer = player.surfPlayer       // oder player.toSurfPlayer()
val velocity: Player? = surfPlayer.velocityPlayer    // null, wenn nicht über diesen Proxy verbunden
```
{% endtab %}

{% tab title="Minestom" %}
```kotlin
import dev.slne.surf.core.api.minestom.util.minestomPlayer
import dev.slne.surf.core.api.minestom.util.surfPlayer

val surfPlayer: SurfPlayer = player.surfPlayer
val minestom: Player? = surfPlayer.minestomPlayer    // null, wenn nicht auf diesem Server
```
{% endtab %}
{% endtabs %}

## PlayerViewer

Ein `PlayerViewer` (`dev.slne.surf.core.api.player.PlayerViewer`) beschreibt, wer nach anderen Spielern fragt. Abfragen mit Viewer (`SurfCoreApi.onlinePlayers(viewer)`, `SurfCoreApi.canSee(viewer, player)`) lassen vanished Spieler weg, die der Viewer nicht sehen darf; ein versteckter Spieler sieht dann genau wie ein Offline-Spieler aus.

| Plattform | Umwandlung | Woher die Permission-Knoten kommen |
| --- | --- | --- |
| Paper | `CommandSender.asPlayerViewer()` | `effectivePermissions` des Spielers |
| Velocity | `CommandSource.asPlayerViewer()` | gecachte LuckPerms-Daten (leer ohne LuckPerms) |
| Minestom | `CommandSender.asPlayerViewer()` | gecachte LuckPerms-Daten (leer ohne LuckPerms) |

Alles, was kein Spieler ist (Konsole usw.), wird zu `PlayerViewer.CONSOLE` und sieht alle.

```kotlin
val visible = SurfCoreApi.onlinePlayers(sender.asPlayerViewer())
```

## Befehlsargumente

Im Paket `dev.slne.surf.core.api.<plattform>.command.argument` liegen CommandAPI-Argumente. Jedes gibt es als Klasse und als Erweiterung für `CommandTree`, `Argument<*>` und `CommandAPICommand`, jeweils mit den Parametern `nodeName`, `optional = false` und einem `block` zum Konfigurieren:

```kotlin
commandTree("whois") {
    offlinePlayerArgument("player") {
        anyExecutor { sender, args ->
            val player: Deferred<SurfPlayer?> by args
            // in einer Coroutine: val target = player.await() ?: return@launch
            // …
        }
    }
}
```

### Spieler

| Erweiterung | Ergebnis | Beschreibung |
| --- | --- | --- |
| `playerArgument(nodeName)` | `SurfPlayer` | Ein im Netzwerk online Spieler. Vorgeschlagen und akzeptiert werden nur Spieler, die der Absender sehen darf (`SurfCoreApi.canSee`); ein versteckter vanished Spieler schlägt fehl wie ein Offline-Spieler. |
| `offlinePlayerArgument(nodeName)` | `Deferred<SurfPlayer?>` | Ein beliebiger bekannter Spieler, aufgelöst über `SurfCoreApi.player(name)` (`null`, wenn niemand den Namen kennt). Schlägt zuerst sichtbare Online-Spieler vor, dann bekannte Namen (höchstens 500). Ein versteckter vanished Spieler erscheint nur unter den bekannten Namen, wie ein Offline-Spieler. |

Die Fehlermeldung von `playerArgument` ist der surf-core-Text `common.command.player-not-found` in der Sprache des Absenders. Auf Minestom nimmt `PlayerArgument` optional einen eigenen `viewerOf: (CommandSender) -> PlayerViewer`.

### Server

| Erweiterung | Paper | Velocity | Minestom | Ergebnis |
| --- | :---: | :---: | :---: | --- |
| `surfServerArgument(nodeName)` | ✓ | ✓ | ✓ | `CommonSurfServer` (Backend oder Proxy) |
| `surfBackendServerArgument(nodeName)` | ✓ | ✓ | ✓ | `SurfServer` (auf Velocity als `CommonSurfServer` typisiert) |
| `surfProxyServerArgument(nodeName)` | ✓ | ✓ | ✓ | `SurfProxyServer` |
| `permissionSurfServerArgument(nodeName)` | ✓ | – | ✓ | `CommonSurfServer`, nur Server, für die der Absender `surf.core.server.<name>` oder `surf.core.server.*` hat |

Die Permission eines Servers liefert auf Paper und Minestom die Erweiterung `CommonSurfServer.permission` (`surf.core.server.<name>`); auf Paper wird sie dabei als Bukkit-Permission angelegt.

## Paper: weitere Hilfen

```kotlin
fun PluginManager.getOrCreatePermission(name: String): Permission
```

Gibt die Bukkit-Permission `name` zurück und legt sie an, wenn es sie noch nicht gibt (siehe [Permissions registrieren](permission-registry.md)).

`dev.slne.surf.core.api.paper.CorePlayerInfoProvider` liefert über `CorePlayerInfoProvider.getServerInfo(uuid)` Name, Anzeigename und Region des Servers eines Spielers (verfügbar nach dem Bootstrap von surf-core-paper). Für den aktuellen Server eines Spielers nimm stattdessen `SurfPlayer.currentServer`.

## Externe Links

* [GitHub – surf-core-api-paper](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/paper/src/main/kotlin/dev/slne/surf/core/api/paper)
* [GitHub – surf-core-api-velocity](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/velocity/src/main/kotlin/dev/slne/surf/core/api/velocity)
* [GitHub – surf-core-api-minestom](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/minestom/src/main/kotlin/dev/slne/surf/core/api/minestom)
