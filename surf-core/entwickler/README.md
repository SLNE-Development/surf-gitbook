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

Jedes Projekt legt die surf-core-Version selbst fest, im Version-Catalog `gradle/libs.versions.toml`. So wechselt ein Plugin die Hauptversion von surf-core nur, wenn jemand die Zeile ändert, und nicht von selbst beim nächsten Build.

{% hint style="warning" %}
Die Hilfsfunktionen `withCoreCommon()`, `withCorePaper()`, `withCoreVelocity()` und `withCoreMinestom()` des surf-api-Gradle-Plugins werden nicht mehr verwendet. Sie binden `surf-core-api-*` mit der Version `+` ein, also immer die neueste, auch über Hauptversionen hinweg. Bestehende Aufrufe ersetzt du durch die Schritte unten (und entfernst dabei eventuelle `resolutionStrategy`-Regeln, die `surf-core-api-*` auf eine Version festnageln).
{% endhint %}

### 1. Version im Catalog festlegen

```toml
# gradle/libs.versions.toml
[versions]
surf-core = "3.0.0"

[libraries]
surf-core-api-common = { module = "dev.slne.surf.core:surf-core-api-common", version.ref = "surf-core" }
surf-core-api-paper = { module = "dev.slne.surf.core:surf-core-api-paper", version.ref = "surf-core" }
surf-core-api-velocity = { module = "dev.slne.surf.core:surf-core-api-velocity", version.ref = "surf-core" }
surf-core-api-minestom = { module = "dev.slne.surf.core:surf-core-api-minestom", version.ref = "surf-core" }
```

Trage nur die Bibliotheken ein, die du brauchst. Die Plattform-Artefakte enthalten `surf-core-api-common`. Die Artefakte liegen unter `https://reposilite.slne.dev/releases`; das surf-api-Gradle-Plugin bringt dieses Repository bereits mit.

### 2. Abhängigkeit und Plugin-Abhängigkeit eintragen

Binde die API als `compileOnly` ein und trage `surf-core` als benötigte Plugin-Abhängigkeit ein, damit surf-core vor deinem Plugin geladen wird. Hat das Modul Tests, die die API brauchen, kommt sie zusätzlich in `testImplementation`.

{% tabs %}
{% tab title="Paper" %}
```kotlin
import dev.slne.surf.api.gradle.util.registerRequired

plugins {
    id("dev.slne.surf.api.gradle.paper-plugin")
}

surfPaperPluginApi {
    serverDependencies {
        registerRequired("surf-core-paper")
    }
}

dependencies {
    compileOnly(libs.surf.core.api.paper)
}
```

Beim Modultyp `paper-raw` (`surfRawPaperApi`) trägst du `surf-core-paper` im `paper { serverDependencies { … } }`-Block von plugin-yml ein.
{% endtab %}

{% tab title="Velocity" %}
```kotlin
plugins {
    id("dev.slne.surf.api.gradle.velocity")
}

velocityPluginFile {
    pluginDependencies {
        // Das surf-api-Plugin legt den Eintrag deaktiviert an; durch einen aktiven ersetzen.
        remove(getByName("surf-core-velocity"))
        register("surf-core-velocity")
    }
}

dependencies {
    compileOnly(libs.surf.core.api.velocity)
}
```
{% endtab %}

{% tab title="Minestom" %}
```kotlin
plugins {
    id("dev.slne.surf.api.gradle.minestom")
}

minestomPluginFile {
    pluginDependencies {
        // Das surf-api-Plugin legt den Eintrag deaktiviert an; durch einen aktiven ersetzen.
        remove(getByName("surf-core-minestom"))
        register("surf-core-minestom")
    }
}

dependencies {
    compileOnly(libs.surf.core.api.minestom)
}
```
{% endtab %}

{% tab title="Plattformunabhängig" %}
```kotlin
plugins {
    id("dev.slne.surf.api.gradle.core")
}

dependencies {
    compileOnly(libs.surf.core.api.common)
}
```

Ein plattformunabhängiges Modul ist kein Plugin und braucht keine Plugin-Abhängigkeit.
{% endtab %}
{% endtabs %}

### Ohne surf-api-Gradle-Plugin

Ohne das Gradle-Plugin trägst du das Repository selbst ein und deklarierst die Plugin-Abhängigkeit im Plugin-Deskriptor deiner Plattform (`paper-plugin.yml`, `velocity-plugin.json`, …):

```kotlin
repositories {
    maven("https://reposilite.slne.dev/releases")
}

dependencies {
    compileOnly(libs.surf.core.api.paper) // oder common, velocity, minestom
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
