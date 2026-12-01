---
description: >-
  Die Server-Typen von surf-core: SurfServer, SurfProxyServer, CommonSurfServer
  und die Ergebnisse beim Weiterleiten von Spielern.
icon: server
---

# Server

surf-core kennt jeden Backend-Server und jeden Proxy im Netzwerk. Die Typen liegen im Paket `dev.slne.surf.core.api.server` und sind auf allen Plattformen verfügbar. Abgefragt werden sie über [`SurfCoreApi`](../surf-core-api.md#serververwaltung).

## Einstieg

```kotlin
val lobby: SurfServer? = SurfCoreApi.getServerWithLeastPlayers("lobby")
val survival: SurfServer? = SurfServer["survival01"]
val here: CommonSurfServer = CommonSurfServer.current()
```

## CommonSurfServer

Gemeinsames, sealed Interface von `SurfServer` (Backend) und `SurfProxyServer` (Proxy):

| Mitglied | Beschreibung |
| --- | --- |
| `name`, `displayName`, `category` | Name, Anzeigename und Kategorie |
| `uuid` | UUID des Servers |
| `state` | `SurfServerState`: `STARTING`, `RUNNING`, `STOPPING` |
| `maxPlayers` | Spielerlimit |
| `startedAt` | Startzeitpunkt |
| `getPlayers()` | Spieler auf diesem Backend bzw. über diesen Proxy verbunden |
| `getPlayerCount()` | Anzahl davon |
| `isProxy()`, `isBackend()` | Typprüfung |

`SurfProxyServer` hat zusätzlich `address` (`InetSocketAddress`).

Companion-Hilfen:

```kotlin
CommonSurfServer["name"]      // Backend oder Proxy
CommonSurfServer.current()    // der Server, auf dem der Code läuft
SurfServer["name"]            // nur Backend
SurfServer.current()          // = SurfCoreApi.getCurrentServer(), nur auf Backends
SurfProxyServer.current()     // = SurfCoreApi.getCurrentProxy(), nur auf Proxies
```

Alle Typen sind mit kotlinx.serialization serialisierbar.

## Verbindungsergebnisse

`SurfPlayer.send(server)` liefert `SurfServerConnectResult(status, velocityMessage)`; `velocityMessage` ist eine optionale Nachricht (`Component?`) vom Proxy:

| `SurfServerConnectResult.Status` | Bedeutung |
| --- | --- |
| `SUCCESS` | Verbunden |
| `SERVER_NOT_FOUND` | Server unbekannt |
| `ALREADY_CONNECTED` | Spieler ist schon dort |
| `CONNECTION_CANCELLED` | Verbindung abgebrochen |
| `CONNECTION_IN_PROGRESS` | Es läuft schon eine Verbindung |
| `SERVER_DISCONNECTED` | Der Zielserver hat die Verbindung getrennt |
| `UNKNOWN_ERROR` | Unbekannter Fehler |
| `NO_PROXY` | Der Spieler ist auf einem Standalone-Server ohne Proxy |

`SurfPlayer.send(proxy)` liefert `SurfProxyServerConnectionResult(status)` mit `SUCCESS`, `SERVER_NOT_FOUND`, `ALREADY_CONNECTED`, `ALREADY_TRANSFERRING`, `NO_PROXY` und `ERR_UNKNOWN`.

Beide haben `isSuccessful()`.

## Events

Start, Online-Gehen und Herunterfahren eines Servers meldet das [Event-System von SurfCoreApi](../surf-core-api.md#events) (`SurfServerStartEvent`, `SurfServerOnlineEvent`, `SurfServerStoppingEvent`).

## Beispiel

```kotlin
val target = SurfCoreApi.getServerWithLeastPlayers("lobby") ?: return
when (SurfCoreApi.player(uuid).send(target).status) {
    SurfServerConnectResult.Status.SUCCESS -> {}
    SurfServerConnectResult.Status.NO_PROXY -> logger.info("Standalone-Server, kein Wechsel möglich")
    else -> logger.info("Wechsel fehlgeschlagen")
}

val online = SurfCoreApi.getServers().sumOf { it.getPlayerCount() }
```

## Externe Links

* [GitHub – Server-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/server)
