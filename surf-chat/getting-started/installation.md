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

Binde surf-core über das [surf-api](https://app.gitbook.com/s/gzrBT4z2A7XDMgPwFSv5/)-Gradle-Plugin in deiner `build.gradle.kts` ein:

```kotlin
// Paper
surfPaperPluginApi {
    withCorePaper()
}

// Minestom
surfMinestomApi {
    withCoreMinestom()
}
```

`withCorePaper()` bzw. `withCoreMinestom()` fügt `dev.slne.surf.core:surf-core-api-paper` bzw. `surf-core-api-minestom` als `compileOnly`-Abhängigkeit hinzu und registriert gleichzeitig `surf-core-paper` bzw. `surf-core-minestom` als benötigte Plugin-Abhängigkeit. Damit wird surf-core vor deinem Plugin geladen; eine eigene Plugin-Abhängigkeit musst du nicht deklarieren.

{% hint style="info" %}
Für plattformunabhängige Module gibt es `withCoreCommon()` (`surf-core-api-common`), für Velocity `withCoreVelocity()`.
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
