---
description: >-
  So bindest du die API von surf-core in ein Paper-, Velocity-, Minestom- oder
  plattformunabhängiges Modul ein.
icon: code
---

# Einstieg für Entwickler

surf-core stellt allen Plugins im Netzwerk eine gemeinsame API bereit: Spieler und Server netzwerkweit, Events über alle Server hinweg und die Feature-APIs (Chat, Clans, Freunde, Einstellungen, Queue, Tab-Liste, …). Die API ist plattformunabhängig; für Paper, Velocity und Minestom gibt es zusätzlich kleine Plattform-Module mit Befehlsargumenten und Hilfsfunktionen.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>SurfCoreApi</strong></td><td>Spieler, Server und Netzwerk-Events</td><td><a href="surf-core-api.md">surf-core-api.md</a></td></tr><tr><td><strong>SurfPlayer</strong></td><td>Ein Spieler mit allen Capabilities</td><td><a href="surf-player.md">surf-player.md</a></td></tr><tr><td><strong>Feature-APIs</strong></td><td>Alle Features mit Plattform-Matrix</td><td><a href="feature-apis.md">feature-apis.md</a></td></tr><tr><td><strong>Plattform-APIs</strong></td><td>Befehlsargumente und Hilfen für Paper, Velocity, Minestom</td><td><a href="plattform-apis.md">plattform-apis.md</a></td></tr></tbody></table>

## Installation

### Mit dem surf-api-Gradle-Plugin

Das surf-api-Gradle-Plugin kennt surf-core direkt. Rufe im Block deines Modultyps die passende `withCore…()`-Funktion auf:

{% tabs %}
{% tab title="Paper" %}
```kotlin
plugins {
    id("dev.slne.surf.api.gradle.paper-plugin")
}

surfPaperPluginApi {
    withCorePaper()
}
```
{% endtab %}

{% tab title="Velocity" %}
```kotlin
plugins {
    id("dev.slne.surf.api.gradle.velocity")
}

surfVelocityApi {
    withCoreVelocity()
}
```
{% endtab %}

{% tab title="Minestom" %}
```kotlin
plugins {
    id("dev.slne.surf.api.gradle.minestom")
}

surfMinestomApi {
    withCoreMinestom()
}
```
{% endtab %}

{% tab title="Plattformunabhängig" %}
```kotlin
plugins {
    id("dev.slne.surf.api.gradle.core")
}

surfCoreApi {
    withCoreCommon()
}
```
{% endtab %}
{% endtabs %}

`withCore…()` fügt `dev.slne.surf.core:surf-core-api-<plattform>:+` als `compileOnly`-Abhängigkeit hinzu (`common`, `paper`, `velocity` oder `minestom`). Die Plattform-Artefakte enthalten `surf-core-api-common`. Zusätzlich trägt das Gradle-Plugin die Plugin-Abhängigkeit ein, damit surf-core vor deinem Plugin geladen wird:

| Modultyp | Block | Eingetragene Abhängigkeit |
| --- | --- | --- |
| Paper-Plugin (`paper-plugin`) | `surfPaperPluginApi` | `surf-core-paper` (required, `serverDependencies`) |
| Velocity (`velocity`) | `surfVelocityApi` | `surf-core-velocity` (`pluginDependencies`) |
| Minestom (`minestom`) | `surfMinestomApi` | `surf-core-minestom` (`pluginDependencies`) |
| Plattformunabhängig (`core`) | `surfCoreApi` | keine (kein Plugin) |

{% hint style="info" %}
Beim Modultyp `paper-raw` (`surfRawPaperApi`) fügt `withCorePaper()` nur die Bibliothek hinzu; die Plugin-Abhängigkeit auf `surf-core-paper` trägst du dort selbst ein.
{% endhint %}

### Ohne Gradle-Plugin

Die API-Artefakte liegen im öffentlichen Maven-Repository:

```kotlin
repositories {
    maven("https://reposilite.slne.dev/releases")
}

dependencies {
    compileOnly("dev.slne.surf.core:surf-core-api-paper:<version>") // oder -common, -velocity, -minestom
}
```

Dann musst du die Plugin-Abhängigkeit selbst deklarieren:

```kotlin
// Paper
surfPaperPluginApi {
    serverDependencies {
        registerRequired("surf-core-paper")
    }
}

// Velocity
velocityPluginFile {
    pluginDependencies {
        register("surf-core-velocity")
    }
}

// Minestom
minestomPluginFile {
    pluginDependencies {
        register("surf-core-minestom")
    }
}
```

### Laufzeit

Auf dem Server muss das surf-core-Plugin der Plattform laufen: `surf-core-paper`, `surf-core-velocity` oder `surf-core-minestom`. Welche Features dort aktiv sind, hängt von der Plattform und den [Feature-Schaltern](feature-schalter.md) ab; siehe [Feature-APIs](feature-apis.md#plattform-matrix).

## Pakete

| Paket | Inhalt |
| --- | --- |
| `dev.slne.surf.core.api` | `SurfCoreApi` |
| `dev.slne.surf.core.api.player` | `SurfPlayer`, `PresenceCapability`, `HistoryCapability`, `PlayerViewer` |
| `dev.slne.surf.core.api.server` | `SurfServer`, `SurfProxyServer`, `CommonSurfServer` |
| `dev.slne.surf.core.api.event` | Netzwerk-Events (`SurfPlayerConnectEvent`, …) |
| `dev.slne.surf.core.api.feature` | `SurfFeatures`, `FeatureDisabledException` |
| `dev.slne.surf.core.api.join` | `JoinRequirement`, `JoinRequirements` |
| `dev.slne.surf.core.api.<feature>` | Feature-APIs (`chat`, `clan`, `friends`, …) |
| `dev.slne.surf.core.api.paper` / `.velocity` / `.minestom` | Plattform-Hilfen und Befehlsargumente |

## Konventionen

Alle Feature-APIs folgen denselben Regeln:

- **Spieler werden per `UUID` identifiziert.** Die gemeinsame API nimmt keine Plattform-Typen wie Bukkits `Player` entgegen. Für die Umwandlung gibt es die [Plattform-Hilfen](plattform-apis.md) (`player.surfPlayer`).
- **Ein Einstiegspunkt pro Feature:** `Surf<Feature>Api` (z. B. `SurfClanApi`), direkt über das Companion-Objekt aufrufbar (`SurfClanApi.findClanByTag("WAR")`) oder über `SurfCoreApi.<feature>`. `INSTANCE` brauchst du nur, um die API als Objekt weiterzugeben.
- **Eine Capability pro Feature für einen Spieler:** `<Feature>Capability`. [`SurfPlayer`](surf-player.md) implementiert alle, also `SurfCoreApi.player(uuid).clan()`.
- **`suspend` heißt Netzwerk.** Methoden, die den Microservice oder Redis fragen können, sind `suspend`. Rufe sie aus einer Coroutine auf und blockiere nie den Main-Thread. Nicht-suspendierende Methoden antworten aus dem Zustand, der auf dem aktuellen Server gecacht ist.
- **Erwartete Fehler sind sealed Results**, z. B. `ClanCreationResult` oder `FriendRequestCreateResult`. Mit `when` prüft der Compiler, dass du jeden Fall behandelst.
- **Events:** Feature-Events (z. B. `PlayerVanishEvent`, `TabEntryRenderEvent`) erben von `SurfSyncEvent` bzw. `SurfAsyncEvent` aus surf-api und laufen über den surf-api-`SurfEventBus`. Die Netzwerk-Events von `SurfCoreApi` sind ein eigenes System, siehe [SurfCoreApi](surf-core-api.md#event-system).
- **Listener sind `fun interface`s**, ein Lambda reicht (`ClanCreatedListener { clan -> … }`).
- **Abgeschaltete Features werfen.** Ist ein Feature auf dem Server abgeschaltet, wirft jeder Aufruf seiner API eine `FeatureDisabledException`, siehe [Feature-Schalter](feature-schalter.md).

## Erstes Beispiel

Ein Paper-Plugin, das beim Betreten des Servers den Clan des Spielers anzeigt und neue Freundschaftsanfragen zählt:

```kotlin
import dev.slne.surf.core.api.SurfCoreApi
import dev.slne.surf.core.api.paper.util.surfPlayer
import dev.slne.surf.core.api.player.sendText
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.launch
import org.bukkit.event.EventHandler
import org.bukkit.event.Listener
import org.bukkit.event.player.PlayerJoinEvent

class JoinListener(private val scope: CoroutineScope) : Listener {

    @EventHandler
    fun onJoin(event: PlayerJoinEvent) {
        val player = event.player.surfPlayer          // SurfPlayer(uuid), kostet nichts

        val requests = player.receivedFriendRequests.size   // aus dem lokalen Cache

        scope.launch {
            val clan = player.clan()                   // suspend: fragt den Microservice
            player.sendText {
                appendInfoPrefix()
                if (clan != null) variableValue("[${clan.tag}] ")
                text("Offene Freundschaftsanfragen: ")
                variableValue(requests.toString())
            }
        }
    }
}
```

Dasselbe funktioniert auf Minestom mit `dev.slne.surf.core.api.minestom.util.surfPlayer` und auf Velocity mit `dev.slne.surf.core.api.velocity.util.surfPlayer` – soweit das jeweilige Feature dort läuft (Clans und Freunde laufen auf allen drei Plattformen).

## Weiter

- [SurfCoreApi](surf-core-api.md) – Spieler, Server, Netzwerk-Events
- [SurfPlayer und Capabilities](surf-player.md)
- [Feature-APIs](feature-apis.md)
- [Feature-Schalter und `FeatureDisabledException`](feature-schalter.md)
- [Join-Requirements](join-requirements.md)
- [Permissions registrieren](permission-registry.md)
- [Config-Store](config-store.md), [Change-Events](change-events.md), [Übersetzungen](uebersetzungen.md), [Fehlerberichte](fehlerberichte.md), [Monitoring](monitoring.md)

## Externe Links

* [GitHub – surf-core API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api)
* [GitHub – API-Konventionen](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/docs/api-conventions.md)
