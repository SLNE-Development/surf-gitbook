---
description: >-
  surf-settings bietet eine typsichere API zur Verwaltung spielerspezifischer
  Einstellungen mit persistenter Datenbankspeicherung und integriertem GUI.
icon: sliders
---

# surf-settings

surf-settings ist ein Feature von surf-core, das eine typsichere und erweiterbare Einstellungsverwaltung für Spieler bereitstellt. Einstellungen werden persistent in einer Datenbank gespeichert und können über ein integriertes GUI oder direkt über die API abgerufen und gesetzt werden.

### Übersicht

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td>🔑 <strong>SettingKey</strong></td><td>Typsichere Schlüssel für Einstellungen definieren</td><td><a href="setting-key.md">setting-key.md</a></td></tr><tr><td>📋 <strong>SettingKeys</strong></td><td>Alle vordefinierten Einstellungsschlüssel im Überblick</td><td><a href="setting-keys.md">setting-keys.md</a></td></tr><tr><td>⚙️ <strong>SurfSettingsApi</strong></td><td>Einstellungen lesen, schreiben und das GUI öffnen</td><td><a href="surf-settings-api.md">surf-settings-api.md</a></td></tr></tbody></table>

### Installation

surf-settings ist ab Version 3.0.0 Teil von **surf-core** (Repository [SLNE-Development/surf-player](https://github.com/SLNE-Development/surf-player)). Binde surf-core über das surf-api-Gradle-Plugin in deiner `build.gradle.kts` ein:

```kotlin
surfPaperPluginApi {
    withCorePaper() // Minestom: withCoreMinestom(), Velocity: withCoreVelocity()
}
```

`withCore…()` fügt `dev.slne.surf.core:surf-core-api-<plattform>` als `compileOnly`-Abhängigkeit hinzu und registriert `surf-core-<plattform>` als benötigte Plugin-Abhängigkeit. Für plattformunabhängige Module gibt es `withCoreCommon()`.

Die Artefakte `dev.slne.surf:surf-settings-api` und `dev.slne.surf.player:surf-player-api` existieren nicht mehr. Die Klassen liegen jetzt im Paket `dev.slne.surf.core.api.settings`.

{% hint style="info" %}
Das Plugin deiner Plattform muss auf dem Server laufen: `surf-core-paper`, `surf-core-minestom` oder `surf-core-velocity`. Einstellungen sind auf allen drei Plattformen verfügbar. Die Einrichtung ist unter [Installation von surf-chat](../../surf-chat/getting-started/installation.md) beschrieben.
{% endhint %}

### Befehle

Spieler öffnen das Menü mit `/settings`, setzen Werte mit `/settings toggle <setting> [on|off]` und zeigen Infos mit `/settings info <setting>` an. Admins nutzen `/surfcore settings refresh|list` (Velocity: `/surfcorevelocity settings ...`; früher `/surfSettings`).

### Externe Links

* [GitHub – Settings-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/settings)
* [GitHub – Migration von Befehlen, Permissions und API](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/docs/command-migration.md)
