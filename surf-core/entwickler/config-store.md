---
description: >-
  Der Config-Store hält die Konfiguration jedes Features zentral in der Datenbank
  und verteilt Änderungen zur Laufzeit an alle Server.
icon: sliders
---

# Config-Store

Die Konfiguration jedes surf-core-Features liegt in **einer Tabelle**, die dem Microservice gehört, statt in YAML-Dateien auf jedem Server. Einträge gelten netzwerkweit, für eine Server-Kategorie oder für einen einzelnen Server. Änderungen erreichen alle Server zur Laufzeit über den [Change-Bus](change-events.md).

{% hint style="warning" %}
`ConfigStore` und `StoredConfig` liegen in `core-client` (`dev.slne.surf.core.core.client.config`) und sind **nicht Teil der veröffentlichten API** (`surf-core-api-*`). Sie sind für Features innerhalb von surf-core gedacht. Fremde Plugins und Werkzeuge (z. B. ein Webinterface) können den Store über die Tabelle und den [Change-Bus](change-events.md) bedienen, siehe [Von außen schreiben](#von-aussen-schreiben).
{% endhint %}

Wie das Team Werte im Spiel liest und ändert (`/surfcore config …`), steht unter [Konfiguration](../team/konfiguration.md).

---

## Datenmodell

Tabelle `config_entries` im Schema `surf-core` (Umgebungsvariable `SURF_CORE_SCHEMA_CORE`, Standard `surf-core`):

| Spalte | Typ | Bedeutung |
|---|---|---|
| `feature` | varchar(64) | Feature-Name (`tab`, `chat`, …; `features` für die Feature-Switches) |
| `scope` | varchar(160) | `global`, `category:<category>` oder `server:<server>` |
| `key` | varchar(255) | Punkt-getrennter Pfad in der Config des Features (`header`, `spam.threshold`) |
| `value` | text | Wert als JSON (`"text"`, `5`, `true`, `["a"]`, `{"a":1}`) |
| `updated_at` | timestamp | letzte Änderung |
| `updated_by` | varchar(64) | Spieler- oder Konsolenname, `default` für gesetzte Defaults, `migration:<server>` für übernommene Dateien |

Primärschlüssel ist `(feature, scope, key)`.

### Scopes und Auflösung

Ein Server `lobby01` in der Kategorie `lobby` sieht pro Feature:

1. die Defaults der Config-Klasse des Features (aus dem Jar),
2. darüber alle `global`-Einträge, dann `category:lobby`, dann `server:lobby01`. Innerhalb eines Scopes gelten flachere Schlüssel zuerst, sodass `formats.vip` ein gespeichertes `formats`-Objekt überschreibt.

Objekte werden Schlüssel für Schlüssel zusammengeführt, alles andere wird ersetzt. Ein gespeichertes Objekt bekommt so auch Schlüssel, die später zu den Defaults hinzukommen.

In Kotlin bildet `ConfigScope` (`dev.slne.surf.core.core.common.config`) die drei Formen ab: `ConfigScope.Global`, `ConfigScope.Category(name)`, `ConfigScope.Server(name)`; `ConfigScope.parse(key)` liest die Textform.

---

## Eine Config registrieren

Eine Config ist eine Configurate-Datenklasse mit Defaults (`@ConfigSerializable`). Das Feature registriert sie in seiner Ladephase und liest danach immer `stored.value`:

```kotlin
@ConfigSerializable
data class MyFeatureConfig(
    val greeting: String = "<green>Willkommen!",
    val cooldownSeconds: Int = 5,
)

object MyFeatureConfigHolder {
    lateinit var stored: StoredConfig<MyFeatureConfig>
        private set

    suspend fun init(dataPath: Path) {
        stored = ConfigStore.register("myfeature", legacyFile = dataPath.resolve("config.yml"))
        stored.onChange { config -> /* zwischengespeicherte Werte neu anwenden */ }
    }
}

val myFeatureConfig: MyFeatureConfig get() = MyFeatureConfigHolder.stored.value
```

Das reale Vorbild ist die Tabliste: `core-client/…/tab/config/tablist-configuration.kt`.

### `ConfigStore.register`

```kotlin
suspend fun <T : Any> register(
    feature: String,
    type: Class<T>,
    section: String? = null,
    legacyFile: Path? = null,
): StoredConfig<T>

suspend inline fun <reified T : Any> register(
    feature: String,
    section: String? = null,
    legacyFile: Path? = null,
): StoredConfig<T>
```

| Parameter | Bedeutung |
|---|---|
| `feature` | Feature-Name, unter dem die Einträge gespeichert werden |
| `type` / `T` | die Config-Klasse mit ihren Defaults |
| `section` | bei mehreren Config-Klassen pro Feature: der oberste Schlüssel, unter dem diese Klasse liegt |
| `legacyFile` | eine vorhandene YAML-Datei, deren Werte einmalig übernommen werden (siehe unten) |

`register` setzt voraus, dass die Plattform `ConfigStore.start(…)` schon aufgerufen hat (das erledigt surf-core selbst, nach dem RabbitMQ-Connect und vor dem Laden der Features). Sonst wirft es `IllegalStateException`.

### `StoredConfig<T>`

| Member | Bedeutung |
|---|---|
| `value: T` | die aktuell wirksame Config dieses Servers |
| `json: JsonObject` | dieselbe Config als JSON |
| `feature`, `section` | wie registriert |
| `onChange(listener: (T) -> Unit)` | wird mit dem neuen Wert aufgerufen, sobald er sich ändert (nicht für den aktuellen Wert) |
| `get(path: String): JsonElement?` | ein Wert der wirksamen Config per Pfad |
| `key(path: String): String` | der Store-Schlüssel eines Pfads (mit `section`-Präfix) |

{% hint style="info" %}
Lies `stored.value` bei jeder Verwendung und nicht einmal beim Start. Nur so wirken Änderungen ohne Neustart. Ein Ergebnis, das nicht zur Config-Klasse passt, wird geloggt und der vorherige Wert bleibt erhalten. Fehler in einem `onChange`-Listener werden geloggt und betreffen andere Listener nicht.
{% endhint %}

Weitere Funktionen von `ConfigStore`: `configsOf(feature)` (registrierte Configs eines Features), `features()` (alle Features mit registrierter Config), `reloadFeature(feature)` (lädt die Einträge eines Features neu, `false` wenn der Microservice nicht erreichbar war), `identity` (Servername und Kategorie), `online` (ob die Einträge vom Microservice stammen).

---

## Defaults

Beim Registrieren schreibt der Server die Defaults der Config-Klasse in den Store: ein `global`-Eintrag pro oberstem Schlüssel, `updated_by = default`. Einträge, die noch `default` tragen, folgen geänderten Defaults neuerer Jars. Einträge, die jemand bearbeitet hat, werden nie überschrieben.

## Werte aus einer Datei übernehmen (`legacyFile`)

Existiert die Datei aus `legacyFile`, werden ihre Werte, die von den Defaults abweichen, einmalig übernommen:

- in den Scope `global`, solange niemand den Schlüssel global bearbeitet hat (der erste Server legt den Netzwerkwert fest),
- sonst in `server:<name>`, wenn der Wert vom globalen abweicht.

Autor ist `migration:<server>`. Danach wird die Datei in `<name>.migrated` umbenannt. Ist der Microservice nicht erreichbar, nutzt der Server die Werte nur lokal und übernimmt sie erst später.

## Speicherort und Verhalten beim Start

| Pfad (im Plugin-Ordner `plugins/surf-core-*/`) | Inhalt |
|---|---|
| `cache/config.json` | alle Einträge, die für diesen Server gelten, Stand des letzten Ladens |
| `cache/effective/<feature>[.<section>].json` | die aktuell wirksame Config (nur zum Lesen) |
| `config-export/<feature>.yml` | Ziel von `/surfcore config export` |

Beim Start lädt der Server über RPC alle für ihn geltenden Einträge (Timeout 10 Sekunden) und schreibt sie nach `cache/config.json`. Ist der Microservice nicht erreichbar, startet er aus dieser Datei (oder mit den Defaults, wenn es keine gibt) und versucht es alle 30 Sekunden erneut.

## Auf Änderungen reagieren

Eine `config`-Nachricht auf dem [Change-Bus](change-events.md) für einen Scope, der diesen Server betrifft, lädt die Einträge des Features neu und aktualisiert alle `StoredConfig`-Objekte des Features. Registrierte `onChange`-Listener laufen danach mit dem neuen Wert. Jedes Neuladen zählt die Metrik `surf_core_config_reloads_total{feature}` (siehe [Monitoring](monitoring.md)).

## Was nicht in den Store gehört

- **Secrets** (Tokens, Passwörter, API-Keys): als Umgebungsvariablen (`SURF_CORE_…`), siehe [Umgebungsvariablen](../betrieb/umgebungsvariablen.md).
- Was ein Server braucht, bevor er den Microservice erreicht oder weiß, wer er ist: Datenbank-, Redis- und RabbitMQ-Verbindung, Servername und Kategorie (`config.yml`).

---

## Feature-Switches

Die Einträge des Pseudo-Features `features` schalten Features pro Server oder Kategorie an und aus: Schlüssel = Feature-Name, Wert `true`/`false`.

- Entschieden wird einmal beim Start. Eine Änderung wirkt beim nächsten Neustart (der Server loggt das).
- Ein abgeschaltetes Feature lädt nichts. Seine API wirft `FeatureDisabledException`.
- Plugins prüfen vorher mit `SurfFeatures.isEnabled("tab")` (`dev.slne.surf.core.api.feature`, Teil der veröffentlichten API); weitere Funktionen: `enabledFeatures()`, `disabledFeatures()`, `requireEnabled(feature)`.

```kotlin
if (SurfFeatures.isEnabled("tab")) {
    // SurfTabApi verwenden
}
```

Details und Liste der Features: [Features](../ueberblick/features.md).

---

## Von außen schreiben

Ein Webinterface oder ein anderes Werkzeug schreibt die Zeile(n) und meldet die Änderung danach auf dem Change-Bus, damit die Server neu laden:

```sql
INSERT INTO "surf-core".config_entries (feature, scope, key, value, updated_at, updated_by)
VALUES ('tab', 'global', 'header', '"<red>Hallo"', now(), 'web:Steve')
ON CONFLICT (feature, scope, key)
DO UPDATE SET value = excluded.value, updated_at = now(), updated_by = excluded.updated_by;
```

```shell
PUBLISH surf-core:changes '{"type":"config","feature":"tab","scope":"global","keys":["header"]}'
```

Für `feature = 'features'` sendest du stattdessen `{"type":"features","scope":"…"}`. Format und Garantien stehen unter [Change-Events](change-events.md).
