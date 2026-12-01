---
description: >-
  Übersicht aller Feature-APIs von surf-core mit Einstiegspunkt, Capability und
  den Plattformen, auf denen sie laufen.
icon: puzzle-piece
---

# Feature-APIs

Jedes Feature von surf-core hat genau einen Einstiegspunkt `Surf<Feature>Api` im Paket `dev.slne.surf.core.api.<feature>` und, wenn es um einzelne Spieler geht, eine `<Feature>Capability`, die [`SurfPlayer`](surf-player.md) implementiert. Die Einstiegspunkte sind auch über [`SurfCoreApi`](surf-core-api.md#feature-apis) erreichbar.

```kotlin
SurfClanApi.findClanByTag("WAR")        // das Feature als Ganzes
SurfCoreApi.clans.findClanByTag("WAR")  // dasselbe Objekt
SurfCoreApi.player(uuid).clan()          // ein Spieler im Feature
```

## Übersicht

| Feature (Schalter) | Einstiegspunkt | `SurfCoreApi.…` | Capability | Seite |
| --- | --- | --- | --- | --- |
| `chat` | `SurfChatApi` | `chat` | `ChatCapability` | [Chat](features/chat.md) |
| `clan` | `SurfClanApi` | `clans` | `ClanCapability` | [Clans](features/clan.md) |
| `connection` | `SurfConnectionApi` | `connections` | `ConnectionCapability` | [Verknüpfte Konten](features/connection.md) |
| `contentcreator` | `SurfContentCreatorApi` | `contentCreators` | `ContentCreatorCapability` | [Content Creator](features/contentcreator.md) |
| `friends` | `SurfFriendsApi` | `friends` | `FriendsCapability` | [Freunde](features/friends.md) |
| `minimap` | `SurfMinimapApi` | `minimap` | `MinimapCapability` | [Minimap](features/minimap.md) |
| `nametag` | `SurfNametagApi` | `nametags` | `NametagCapability` | [Nametags](features/nametag.md) |
| `playtime` | `SurfPlaytimeApi` | `playtime` | `PlaytimeCapability` | [Spielzeit](features/playtime.md) |
| `profile` | `SurfProfileApi` | `profile` | `ProfileCapability` | [Profil](features/profile.md) |
| `queue` | `SurfQueueApi` | `queue` | `QueueCapability` | [Queue](features/queue.md) |
| `settings` | `SurfSettingsApi` | `settings` | `SettingsCapability` | [Einstellungen](features/settings/README.md) |
| `tab` | `SurfTabApi` | `tab` | `TabCapability` | [Tab-Liste](features/tab.md) |
| `vanish` | `SurfVanishApi` | `vanish` | `VanishCapability` | [Vanish](features/vanish.md) |
| `join` | `JoinRequirements` | – | – | [Join-Requirements](join-requirements.md) |
| `bitmap` | Funktionen in `api.bitmap` | – | – | [Bitmap](features/bitmap.md) |
| – | `SurfServer`, `SurfProxyServer` | `getServers()` usw. | `PresenceCapability` | [Server](features/server.md) |
| – | Datentypen in `api.shrieker` | – | – | [Reports](features/shrieker.md) |

Die Features `essentials`, `deathmessages`, `discord-link`, `commandcontrol`, `maintenance` und `premium` haben keine öffentliche API. `discord-link` und `maintenance` arbeiten als [Join-Requirements](join-requirements.md). Config-Store, Übersetzungen, Fehlerberichte und Monitoring sind auf eigenen Seiten beschrieben: [Config-Store](config-store.md), [Übersetzungen](uebersetzungen.md), [Fehlerberichte](fehlerberichte.md), [Monitoring](monitoring.md).

## Plattform-Matrix

Welche Plattform ein Feature hostet, legt das surf-core-Plugin der Plattform fest. ✓ heißt: Das Feature läuft dort (sofern es nicht per [Feature-Schalter](feature-schalter.md) abgeschaltet ist).

| Feature | Paper | Minestom | Velocity |
| --- | :---: | :---: | :---: |
| Chat (`chat`) | ✓ | ✓ | |
| Clans (`clan`) | ✓ | ✓ | ✓ |
| Verknüpfte Konten (`connection`) | (✓) | (✓) | ✓ |
| Content Creator (`contentcreator`) | ✓ | ✓ | |
| Freunde (`friends`) | ✓ | ✓ | ✓ |
| Minimap (`minimap`) | ✓ | ✓ | |
| Nametags (`nametag`) | ✓ | ✓ | |
| Spielzeit (`playtime`) | ✓ | ✓ | |
| Profil (`profile`) | ✓ | ✓ | |
| Queue (`queue`) | ✓ | ✓ | ✓ |
| Einstellungen (`settings`) | ✓ | ✓ | ✓ |
| Tab-Liste (`tab`) | ✓ | ✓ | |
| Vanish (`vanish`) | ✓ | | |
| Join-Requirements (`join`) | ✓ | ✓ | ✓ |
| Bitmap (`bitmap`) | ✓ | ✓ | |

(✓) Verknüpfte Konten: Das Feature (Befehle, Verwaltung) läuft nur auf Velocity. Die Lese-Methoden von `SurfConnectionApi` fragen den Microservice und werden auch auf Paper und Minestom genutzt (z. B. von der Content-Creator-Funktion).

`SurfCoreApi`, `SurfPlayer` mit `PresenceCapability` und `HistoryCapability` sowie die Server-Typen gibt es auf allen Plattformen.

{% hint style="warning" %}
Ruf eine Feature-API nur auf Plattformen auf, die das Feature hosten. Fehlt die Implementierung, schlägt der Aufruf fehl, sobald der Service bzw. die Plattform-Implementierung aufgelöst wird; eine `FeatureDisabledException` gibt es dafür nicht. Siehe [Feature-Schalter](feature-schalter.md).
{% endhint %}

## Gemeinsame Muster

### Ergebnisse

Erwartete Fehler sind sealed Results:

```kotlin
when (val result = player.sendFriendRequest(target)) {
    is FriendRequestCreateResult.Success -> {}
    is FriendRequestCreateResult.AlreadyFriends -> {}
    is FriendRequestCreateResult.AlreadySentFriendRequest -> {}
    is FriendRequestCreateResult.AlreadyReceivedFriendRequest -> {}
    is FriendRequestCreateResult.OnCooldown -> println("Erneut in ${result.remaining}")
    is FriendRequestCreateResult.Blocked -> {}
    is FriendRequestCreateResult.RequestsDisabled -> {}
}
```

### Listener

Listener sind `fun interface`s und werden an der Feature-API registriert:

```kotlin
SurfClanApi.registerListener(ClanCreatedListener { clan -> logger.info("${clan.name} wurde gegründet") })
SurfContentCreatorApi.registerStateChangeListener { playerUuid, platform, state -> /* … */ }
```

### Events

Feature-Events erben von `SurfSyncEvent` oder `SurfAsyncEvent` aus surf-api und laufen über den `SurfEventBus` von surf-api (`dev.slne.surf.api.core.event`):

| Event | Typ | Feature | Plattform |
| --- | --- | --- | --- |
| `PlayerVanishEvent(playerUuid)` | sync | Vanish | Paper |
| `PlayerReappearEvent(playerUuid)` | sync | Vanish | Paper |
| `AfkStateChangeEvent(playerUuid, isAfk)` | sync | Spielzeit | Paper, Minestom |
| `TabEntryRenderEvent(playerUuid, name, order)` | async, cancellable | Tab-Liste | Paper, Minestom |

```kotlin
import dev.slne.surf.api.core.event.SurfEventBus
import dev.slne.surf.api.core.event.on
import dev.slne.surf.api.core.event.onAsync

SurfEventBus.on<PlayerVanishEvent> { event -> /* … */ }
SurfEventBus.onAsync<TabEntryRenderEvent> { event -> /* … */ }
```

Die netzwerkweiten Events von `SurfCoreApi` (Spieler betritt/verlässt das Netzwerk, Serverstart) sind ein eigenes System, siehe [SurfCoreApi](surf-core-api.md#event-system).

## Externe Links

* [GitHub – API-Konventionen](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/docs/api-conventions.md)
* [GitHub – Feature-APIs](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api)
