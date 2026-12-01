---
description: >-
  Der Change-Bus meldet über einen Redis-Pub/Sub-Kanal, wenn Config, Feature-Switches,
  Übersetzungen oder Commandcontrol-Gruppen geändert wurden.
icon: tower-broadcast
---

# Change-Events

Alles, was in surf-core außerhalb des Spiels bearbeitet werden kann, kündigt eine Änderung auf **einem einfachen Redis-Pub/Sub-Kanal** an:

```
surf-core:changes
```

Die Nachricht ist ein UTF-8-JSON-Objekt. Sie ist bewusst kein surf-redis-Event (die sind an Kotlin-Klassennamen gebunden): Alles, was mit Redis sprechen kann, kann eine Änderung veröffentlichen. Der Microservice veröffentlicht nach Änderungen im Spiel (z. B. `/surfcore config set …`) genau dieselben Nachrichten, es gibt also nur einen Weg.

---

## Zustellung und Garantien

| Eigenschaft | Verhalten |
|---|---|
| Transport | Redis Pub/Sub (Redisson-Topic, String-Codec), nicht RabbitMQ |
| Zustellung | **keine Garantie**: ein Server, der gerade offline ist oder neu verbindet, verpasst Nachrichten. Er liest beim nächsten Start ohnehin den vollständigen Stand. |
| Inhalt | Nachrichten sind **Hinweise zum Neuladen**, nicht die Daten selbst. Empfänger lesen den aktuellen Stand über den Microservice aus der Datenbank. |
| Wiederholung | zweimal dieselbe Nachricht ist harmlos |
| Eigene Nachrichten | ein Prozess empfängt auch die Nachrichten, die er selbst veröffentlicht hat |
| Vor dem Connect | `publish` vor dem Redis-Connect verwirft die Nachricht mit einer Warnung und gibt `0` zurück |
| Fehler im Handler | werden geloggt und betreffen andere Handler nicht |

Jede empfangene Nachricht zählt die Metrik `surf_core_change_events_total{type}` (siehe [Monitoring](monitoring.md)).

## Regeln für jede Nachricht

- Ein JSON-Objekt mit dem nicht leeren String-Feld **`type`**. Nachrichten ohne Objekt oder ohne String-`type` werden mit einer Warnung ignoriert.
- Unbekannte Felder werden ignoriert. Neue optionale Felder brechen ältere Server also nicht. Ein Feld entfernen, umbenennen oder seine Bedeutung ändern braucht einen neuen `type`.

Gemeinsame Feldtypen:

| Name | JSON | Bedeutung |
|---|---|---|
| scope | string | `global`, `category:<category>` oder `server:<server>` (Namen wie in der `config.yml` des Servers) |
| feature | string | Feature-Name (`tab`, `chat`, `clan`, …; `features` für die Switches) |

---

## Nachrichtentypen

### `config`

Ein Eintrag eines Features im [Config-Store](config-store.md) hat sich geändert.

```json
{"type": "config", "feature": "tab", "scope": "server:lobby01", "keys": ["header", "footer"]}
```

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `feature` | ja | Feature-Name |
| `scope` | ja | betroffener Scope |
| `keys` | nein | geänderte Pfade (`header`, `formats.default`); fehlt es, kann sich alles am Feature geändert haben |

**Empfänger:** Jeder Server, dessen Scope passt (`global`, die eigene Kategorie, der eigene Servername), lädt die Einträge des Features neu, aktualisiert seine Cache-Datei und wendet die Werte ohne Neustart an. Andere Server ignorieren die Nachricht.

### `features`

Ein Feature-Switch hat sich geändert (Einträge des Pseudo-Features `features`).

```json
{"type": "features", "scope": "server:lobby01", "features": ["tab"]}
```

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `scope` | ja | betroffener Scope |
| `features` | nein | geschaltete Features; fehlt es, kann sich jeder Switch geändert haben |

**Empfänger:** Passende Server aktualisieren ihre Cache-Datei und loggen, dass die Änderung **beim nächsten Neustart** wirkt. Ein Feature wird nie zur Laufzeit geladen oder entladen.

### `translation`

Texte einer Sprache in der Tabelle `translations` haben sich geändert. Der Microservice veröffentlicht sie nach `/surfcore i18n set` (ein Schlüssel) und `/surfcore i18n reload` (eine Nachricht pro Sprache ohne `keys`).

```json
{"type": "translation", "language": "de", "keys": ["friends.add.sent"]}
```

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `language` | ja | `de` oder `en` |
| `keys` | nein | geänderte Schlüssel; fehlt es oder ist es leer, kann sich jeder Text der Sprache geändert haben |

**Empfänger:** Jeder Server (Paper, Minestom, Velocity) holt die genannten Texte vom Microservice. Ein Schlüssel ohne gespeicherten Text fällt auf den Default aus dem Jar zurück. Siehe [Übersetzungen](uebersetzungen.md).

### `commandcontrol`

Commandcontrol-Gruppen in der Tabelle `command_control_groups` haben sich geändert. Der Microservice veröffentlicht sie nach jeder Änderung über `/surfcore commandcontrol …` und nach `/surfcore commandcontrol reload` (global, ohne `groups`).

```json
{"type": "commandcontrol", "scope": "server:event01", "groups": ["warp"]}
```

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `scope` | nein | Scope der geänderten Zeilen; fehlt es, lädt jeder Server neu |
| `groups` | nein | geänderte Gruppen; fehlt es, kann sich jede Gruppe des Scopes geändert haben |

**Empfänger:** Jeder Paper-Server mit passendem Scope lädt alle Gruppen vom Microservice neu und schickt seinen Spielern den Befehlsbaum neu. Siehe [Commandcontrol](../team/commandcontrol.md).

---

## Von außen veröffentlichen

Ein Webinterface bearbeitet die Datenbank und veröffentlicht danach die passende Nachricht:

```shell
PUBLISH surf-core:changes '{"type":"config","feature":"tab","scope":"global"}'
PUBLISH surf-core:changes '{"type":"translation","language":"de","keys":["friends.add.sent"]}'
```

Jeder Redis-Client kann den Kanal auch abonnieren (`SUBSCRIBE surf-core:changes`), etwa um auf Config-Änderungen zu reagieren.

## In Kotlin (innerhalb von surf-core)

{% hint style="warning" %}
`Changes` und `ChangeTypes` liegen in `core-common` (`dev.slne.surf.core.core.common.change`) und sind **nicht Teil der veröffentlichten API**. Fremde Plugins nutzen den Kanal direkt über Redis.
{% endhint %}

```kotlin
// abonnieren
val subscription = Changes.subscribe(ChangeTypes.CONFIG) { change ->
    val feature = change.string("feature") ?: return@subscribe
    val keys = change.strings("keys")      // null, wenn das Feld fehlt
    reload(feature, keys)
}
subscription.unsubscribe()

// veröffentlichen (suspend, gibt die Zahl der Empfänger zurück)
Changes.publish(ChangeTypes.config("tab", "global", listOf("header")))
Changes.publish("my-type") { put("id", JsonPrimitive(42)) }
```

| API | Bedeutung |
|---|---|
| `Changes.CHANNEL` | `"surf-core:changes"` |
| `Changes.subscribe(type, handler): ChangeSubscription` | Handler für jeden `type`; läuft auf einem Hintergrund-Dispatcher, darf suspendieren. Handler können jederzeit registriert werden, auch vor dem Connect. |
| `Changes.publish(change: JsonObject): Long` | veröffentlicht ein fertiges Objekt; ohne String-`type` wirft es `IllegalArgumentException` |
| `Changes.publish(type) { … }: Long` | baut und veröffentlicht eine Nachricht |
| `Changes.change(type) { … }: JsonObject` | baut eine Nachricht, ohne sie zu senden |
| `ChangeMessage.type`, `.fields` | Typ und das ganze Objekt |
| `ChangeMessage.string(name)` | String-Feld oder `null` |
| `ChangeMessage.strings(name)` | String-Array (Nicht-Strings übersprungen) oder `null` |

Builder in `ChangeTypes`: `config(feature, scope, keys?)`, `features(scope, features?)`, `translation(language, keys?)`, `commandControl(scope, groups?)`; Konstanten `CONFIG`, `FEATURES`, `TRANSLATION`, `COMMANDCONTROL`.

Die Plattform-Plugins verbinden den Bus nach ihrem Redis-Connect, der Microservice direkt nach seinem eigenen.

### Einen neuen Typ hinzufügen

1. Einen kurzen `type` in Kleinbuchstaben wählen und als Konstante (und Builder, wenn er Felder hat) in `ChangeTypes` ergänzen.
2. Den Typ mit Beispiel und Feldern dokumentieren.
3. Auf den Clients abonnieren und im Microservice nach dem Datenbank-Schreibvorgang veröffentlichen.
