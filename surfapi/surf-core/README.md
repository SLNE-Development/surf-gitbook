---
description: >-
  surf-core ist die zentrale Infrastruktur-Bibliothek des Surf-Netzwerks. Sie
  stellt netzwerkweite Spielerverwaltung, Serververwaltung und ein plattformübergreifendes
  Event-System bereit.
icon: server
---

# surf-core

surf-core ist das Herzstück des Surf-Netzwerks. Es stellt grundlegende Dienste bereit, die von allen anderen Modulen genutzt werden: netzwerkweite Spieler- und Serververwaltung, plattformübergreifende Events und Spielerweiterleitung zwischen Backend-Servern. Seit Version 3.0.0 enthält surf-core außerdem alle Features des früheren surf-player (Chat, Clans, Freunde, Einstellungen, Nametags, Vanish, …).

### Übersicht

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td>🌐 <strong>SurfCoreApi</strong></td><td>Spieler, Server und Events netzwerkweit verwalten</td><td><a href="surf-core-api.md">surf-core-api.md</a></td></tr><tr><td>👤 <strong>SurfPlayer</strong></td><td>Netzwerkweite Spieler-Repräsentation</td><td><a href="surf-player.md">surf-player.md</a></td></tr></tbody></table>

### Installation

surf-core wird über das surf-api-Gradle-Plugin eingebunden. Wähle im Block deines Modultyps das Modul deiner Plattform:

```kotlin
surfPaperPluginApi {
    withCorePaper()
}

surfVelocityApi {
    withCoreVelocity()
}

surfMinestomApi {
    withCoreMinestom()
}

// plattformunabhängige Module (dev.slne.surf.api.gradle.core)
surfCoreApi {
    withCoreCommon()
}
```

`withCore…()` fügt `dev.slne.surf.core:surf-core-api-<plattform>` als `compileOnly`-Abhängigkeit hinzu und registriert auf Paper, Velocity und Minestom das Plugin `surf-core-paper`, `surf-core-velocity` bzw. `surf-core-minestom` als benötigte Abhängigkeit. Eine manuelle Abhängigkeit ist nicht nötig.

{% hint style="info" %}
Das frühere Artefakt `dev.slne.surf.player:surf-player-api` und die Plugins `surf-player-paper`, `surf-player-minestom` und `surf-player-velocity` gibt es nicht mehr. Die Pakete `dev.slne.surf.player.api.<feature>` heißen jetzt `dev.slne.surf.core.api.<feature>`, die surf-core-2.x-Pakete `dev.slne.surf.core.api.common.*` jetzt `dev.slne.surf.core.api.*`.
{% endhint %}

### Befehle

Die Team- und Admin-Befehle von surf-core liegen unter `/surfcore` (Paper und Minestom) bzw. `/surfcorevelocity` (Velocity) und benötigen die Permission `surf.core.admin`. Die früheren Netzwerkbefehle heißen jetzt z. B. `/surfcore network server <server>` (früher `/nserver`), `/surfcore network teleport <player>` (früher `/ntp`) und `/surfcore network lastseen <player>` (früher `/lastseen`). `/hub` und `/whereami` bleiben Spielerbefehle.

### Externe Links

* [GitHub – surf-core API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api)
* [GitHub – Migration von Befehlen, Permissions und API](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/docs/command-migration.md)
