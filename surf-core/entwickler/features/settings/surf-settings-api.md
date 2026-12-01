---
description: >-
  SurfSettingsApi ist die zentrale Schnittstelle zum Lesen, Schreiben und
  Verwalten von Spielereinstellungen.
icon: gear
---

# SurfSettingsApi

`SurfSettingsApi` (`dev.slne.surf.core.api.settings`) ist der Einstiegspunkt der Einstellungen von surf-core. Es erlaubt den typsicheren Zugriff auf Spielereinstellungen, das Speichern von Werten sowie das Öffnen des Einstellungsmenüs.

## Zugriff

Die API ist über das Companion-Objekt direkt erreichbar (alternativ über `SurfCoreApi.settings`):

```kotlin
import dev.slne.surf.core.api.settings.SurfSettingsApi
import dev.slne.surf.core.api.settings.setting.SettingKeys

val value = SurfSettingsApi.getSettingValue(player.uniqueId, SettingKeys.CHAT_PINGS)
```

Alles, was einen einzelnen Spieler betrifft, ist zusätzlich über die `SettingsCapability` erreichbar (`SurfCoreApi.player(uuid)`):

```kotlin
val player = SurfCoreApi.player(player.uniqueId)

player.setting(SettingKeys.CHAT_PINGS)                // gecachter Wert
player.loadSetting(SettingKeys.CHAT_PINGS)            // lädt den Wert zuerst (suspend)
player.saveSetting(SettingKeys.CHAT_PINGS, false)     // speichern (suspend)
player.openSettingsMenu()
```

## Methoden

### Wert lesen (synchron, gecacht)

```kotlin
fun <T : Any> getSettingValue(playerUuid: UUID, key: SettingKey<T>): T
```

Gibt den auf diesem Server gecachten Wert der Einstellung zurück. Hat der Spieler keinen eigenen Wert (oder ist er hier nicht gecacht), kommt der Standardwert der registrierten Einstellung bzw. der `defaultValue` des [`SettingKey`](setting-key.md).

{% hint style="info" %}
Diese Methode ist synchron und greift nur auf den Cache zu. Gecacht sind die Spieler, die auf diesem Server online sind. Für alle anderen nimm `getCachedValueOrLoad`.
{% endhint %}

### Wert lesen (suspend, mit Fallback auf den Microservice)

```kotlin
suspend fun <T : Any> getCachedValueOrLoad(playerUuid: UUID, key: SettingKey<T>): T
```

Ist der Spieler auf diesem Server gecacht, kommt der Wert aus dem Cache. Sonst wird er beim Microservice geladen, **ohne** ihn zu cachen, damit er nie veraltet ist (der Spieler kann ihn auf einem anderen Server jederzeit ändern).

### Wert speichern

```kotlin
suspend fun <T : Any> saveSetting(playerUuid: UUID, key: SettingKey<T>, value: T)
```

Speichert einen Einstellungswert persistent für einen Spieler.

```kotlin
// Beispiel: Chat-Pings für einen Spieler deaktivieren
SurfSettingsApi.saveSetting(player.uniqueId, SettingKeys.CHAT_PINGS, false)
```

{% hint style="warning" %}
`saveSetting` ist eine Suspend-Funktion. Ist der Key nicht registriert (siehe `createSetting`), passiert nichts: Der Wert wird ohne Fehlermeldung verworfen.
{% endhint %}

### Einstellung erstellen (registrieren)

```kotlin
suspend fun <T : Any> createSetting(key: SettingKey<T>): Setting
```

Registriert eine Einstellung anhand eines [`SettingKey`](setting-key.md) mit dessen Standardwert beim Microservice, falls sie noch nicht existiert, und gibt die Definition zurück. Rufe sie beim Start deines Plugins auf, bevor die Einstellung gesetzt wird. Die eingebauten [`SettingKeys`](setting-keys.md) registriert surf-core selbst.

```kotlin
// Beim Plugin-Start
SurfSettingsApi.createSetting(MY_CUSTOM_KEY)
```

### Einstellungsdefinition abrufen

```kotlin
fun <T : Any> getSetting(key: SettingKey<T>): Setting?
```

Gibt die `Setting`-Definition zurück, sofern sie registriert ist.

### Alle Einstellungen abrufen

```kotlin
fun getSettings(): ObjectSet<Setting>
```

Gibt alle registrierten `Setting`-Definitionen zurück.

### Einstellungs-GUI öffnen

```kotlin
fun openSettingsGui(playerUuid: UUID)
```

Öffnet das Einstellungsmenü für den Spieler, wenn er auf diesem Server online ist (Paper und Minestom). Auf Velocity tut der Aufruf nichts.

```kotlin
// GUI für den anfragenden Spieler öffnen
SurfSettingsApi.openSettingsGui(player.uniqueId)
```

## Vollständiges Beispiel

```kotlin
import dev.slne.surf.core.api.settings.SurfSettingsApi
import dev.slne.surf.core.api.settings.setting.SettingKey
import dev.slne.surf.core.api.settings.setting.SettingKeys
import net.kyori.adventure.key.Key

// Eigenen Key definieren
val MY_FEATURE_KEY = SettingKey.ofBoolean(
    Key.key("myplugin", "feature-enabled"),
    defaultValue = true
)

// Beim Start registrieren
suspend fun onEnable() {
    SurfSettingsApi.createSetting(MY_FEATURE_KEY)
}

// Wert lesen
fun isFeatureEnabled(playerUuid: UUID): Boolean {
    return SurfSettingsApi.getSettingValue(playerUuid, MY_FEATURE_KEY)
}

// Wert speichern
suspend fun disableFeature(playerUuid: UUID) {
    SurfSettingsApi.saveSetting(playerUuid, MY_FEATURE_KEY, false)
}
```

## Externe Links

* [GitHub – SurfSettingsApi.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/settings/SurfSettingsApi.kt)
* [GitHub – SettingsCapability.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/settings/SettingsCapability.kt)
