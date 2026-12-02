---
icon: bolt
description: >-
  Erfahre, wie du die Chat-API von surf-core als Abhängigkeit in dein Projekt einbindest.
---

# Installation

{% hint style="info" %}
surf-chat ist die Chat-Funktion von **surf-core** (Repository [SLNE-Development/surf-player](https://github.com/SLNE-Development/surf-player)). Die Chat-API ist Teil von `surf-core-api-common` und damit in jedem `surf-core-api-<plattform>`-Artefakt enthalten.
{% endhint %}

Die API wird als `compileOnly`-Abhängigkeit eingebunden. Das surf-core-Plugin der jeweiligen Plattform muss auf dem Server laufen, um zur Laufzeit verfügbar zu sein.

## Abhängigkeit hinzufügen

Lege die surf-core-Version im Version-Catalog deines Projekts fest:

```toml
# gradle/libs.versions.toml
[versions]
surf-core = "3.0.0"

[libraries]
surf-core-api-paper = { module = "dev.slne.surf.core:surf-core-api-paper", version.ref = "surf-core" }
surf-core-api-minestom = { module = "dev.slne.surf.core:surf-core-api-minestom", version.ref = "surf-core" }
```

Binde die API dann mit dem [surf-api](https://app.gitbook.com/s/gzrBT4z2A7XDMgPwFSv5/)-Gradle-Plugin in deiner `build.gradle.kts` ein und trage `surf-core` als benötigte Plugin-Abhängigkeit ein, damit es vor deinem Plugin geladen wird:

```kotlin
// Paper
import dev.slne.surf.api.gradle.util.registerRequired

surfPaperPluginApi {
    serverDependencies {
        registerRequired("surf-core-paper")
    }
}

dependencies {
    compileOnly(libs.surf.core.api.paper)
}
```

```kotlin
// Minestom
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

{% hint style="info" %}
Die Hilfsfunktionen `withCorePaper()` / `withCoreMinestom()` des surf-api-Gradle-Plugins werden nicht mehr verwendet: Sie binden immer die neueste surf-core-Version (`+`) ein, auch über Hauptversionen hinweg. Für plattformunabhängige Module nutzt du `surf-core-api-common`, für Velocity `surf-core-api-velocity`; Details stehen im Entwickler-Einstieg der surf-core-Dokumentation.
{% endhint %}

Der Chat ist auf Paper und Minestom verfügbar, nicht auf Velocity.

## Zugriff auf die API

Nach der Einbindung ist die API über das Companion-Objekt `SurfChatApi` direkt zugänglich:

```kotlin
import dev.slne.surf.core.api.chat.SurfChatApi

// Nachrichten-Verlauf abrufen
val history = SurfChatApi.lookupHistory(HistoryFilter.empty())
```

Alles, was einen einzelnen Spieler betrifft, erreichst du zusätzlich über `SurfCoreApi.player(uuid)` (`ChatCapability`):

```kotlin
val ignored = SurfCoreApi.player(uuid).ignoreList()
```

{% hint style="warning" %}
Greife erst nach dem Start des surf-core-Plugins auf `SurfChatApi` zu. Ein zu früher Zugriff (z. B. während `onLoad`) führt zu einem Fehler, da der Service noch nicht registriert ist.
{% endhint %}

## Externe Links

* [GitHub – surf-player Repository (surf-core)](https://github.com/SLNE-Development/surf-player)
* [GitHub – Chat-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/chat)
