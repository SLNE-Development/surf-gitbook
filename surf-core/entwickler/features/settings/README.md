---
description: >-
  Die Einstellungs-API von surf-core verwaltet spielerspezifische Einstellungen
  typsicher, mit Speicherung im Microservice und einem Menü im Spiel.
icon: sliders
---

# Einstellungen

Die Einstellungen (Feature `settings`) sind eine typsichere und erweiterbare Verwaltung von Spielereinstellungen. Die Werte speichert der Microservice; der Server, auf dem ein Spieler online ist, hält seine Einstellungen im Cache. Spieler ändern sie im Einstellungsmenü, Plugins über die API.

Die API liegt im Paket `dev.slne.surf.core.api.settings` und läuft auf **Paper, Minestom und Velocity** (siehe [Plattform-Matrix](../../feature-apis.md#plattform-matrix)). Die Einbindung ist unter [Einstieg](../../README.md) beschrieben.

### Übersicht

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>SettingKey</strong></td><td>Typsichere Schlüssel für Einstellungen definieren</td><td><a href="setting-key.md">setting-key.md</a></td></tr><tr><td><strong>SettingKeys</strong></td><td>Alle eingebauten Einstellungsschlüssel</td><td><a href="setting-keys.md">setting-keys.md</a></td></tr><tr><td><strong>SurfSettingsApi</strong></td><td>Einstellungen lesen, schreiben und das Menü öffnen</td><td><a href="surf-settings-api.md">surf-settings-api.md</a></td></tr></tbody></table>

### Kurz

```kotlin
val player = SurfCoreApi.player(uuid)

if (player.setting(SettingKeys.CHAT_PINGS)) playPing()
player.saveSetting(SettingKeys.DIRECT_MESSAGES, false)   // suspend
player.openSettingsMenu()

// Eigene Einstellung (einmal beim Start registrieren)
val MY_TOGGLE = SettingKey.ofBoolean(Key.key("myplugin", "toggle"), defaultValue = true)
SurfSettingsApi.createSetting(MY_TOGGLE)                 // suspend
```

### Befehle

Spieler öffnen das Menü mit `/settings`; die Befehle sind unter [Spielerbefehle](../../../spieler/README.md) beschrieben, die Admin-Aktionen unter `/surfcore settings` bzw. `/surfcorevelocity settings` unter [Team](../../../team/README.md).

### Externe Links

* [GitHub – Settings-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/settings)
