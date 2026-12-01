---
description: >-
  Wie surf-core seine Texte in Deutsch und Englisch verwaltet: Dateiformat,
  Schlüssel, Platzhalter, Listen, Sprachwahl und Code.
icon: language
---

# Übersetzungen

Jeder Text, den ein Spieler von surf-core sieht, ist ein **Übersetzungsschlüssel** mit einem deutschen und einem englischen Text. Konsolen- und Log-Texte bleiben englisch und werden nicht übersetzt. Permission-Nodes, Befehlsnamen und Argumente sind keine Texte.

Wie das Team Texte live ändert (`/surfcore i18n`), steht unter [Übersetzungen (Team)](../team/uebersetzungen.md).

{% hint style="warning" %}
Das Übersetzungssystem (`SurfTranslations`, `Translator`, die Text-Dateien) gehört zu surf-cores Implementierung (`core-common`, `core-client`) und ist **nicht Teil der veröffentlichten API**. Diese Seite richtet sich an Entwickler, die an surf-core-Features arbeiten. Fremde Plugins können über die Settings-API die Sprachwahl eines Spielers lesen, siehe [Sprache des Spielers](#sprache-des-spielers).
{% endhint %}

---

## Aufbau

```
Jar: i18n/<feature>/de.yml, en.yml ──seed──▶ Microservice ── Tabelle "surf-core".translations
                                                │  RPC findAllTranslations / findTranslations
                                                ▼
jeder Server: SurfTranslations.bundle (Defaults aus dem Jar + Texte aus der Datenbank)
                │   cache/translations.json für Starts ohne Microservice
                ▼
Translator: Sprache des Spielers → Deutsch → der Schlüssel selbst
```

- **Quelle der Wahrheit** ist die Tabelle `translations` (`language`, `key`, `text`, `edited`, `updated_at`) im Schema `surf-core`, die dem Microservice gehört.
- **Defaults** liegen im Jar. Beim Start trägt der Microservice fehlende Schlüssel ein und aktualisiert Texte, die niemand bearbeitet hat (`edited = false`), wenn sich ihr Default geändert hat. Ein bearbeiteter Text wird nie überschrieben.
- **Server** (Paper, Minestom, Velocity; Feature `i18n`, direkt nach `core` geladen) laden die Defaults aus dem Jar, dann `plugins/<plugin>/cache/translations.json`, dann alles vom Microservice (der Cache wird dabei neu geschrieben). Ohne Microservice startet ein Server mit dem Cache oder, beim allerersten Start, mit den Defaults.
- **Live-Änderungen** kommen als `translation`-Nachricht über den [Change-Bus](change-events.md#translation); jeder Server lädt genau die genannten Schlüssel neu.

---

## Dateien

Alle Texte liegen in `core/core-common/src/main/resources/i18n/<feature>/de.yml` und `en.yml`. core-common steckt in jedem Plattform-Plugin und im Microservice (der die Texte einspielt).

**Eigene Texte für ein Feature registrieren:** Ordner `i18n/<feature>/` mit `de.yml` und `en.yml` anlegen. Der Build schreibt die Ordnerliste automatisch nach `i18n/index.txt` (Task `generateI18nIndex`), sonst ist nichts zu registrieren.

```yaml
# Texte des friends-Features. Schlüssel: friends.<area>.<name>.
friends.help.title: 'Freunde'
friends.request.already-friends: '<error-prefix/><error>Du bist bereits mit </error>{player}<error> befreundet.</error>'
```

- Jede Datei ist eine Map von Schlüssel auf Text. Verschachtelte Maps werden mit `.` zusammengesetzt, **Listen sind nicht erlaubt** (Fehler beim Laden). Üblich ist die flache Form mit vollen Schlüsseln.
- Texte in einfachen Anführungszeichen `'…'`; ein Apostroph darin wird verdoppelt (`''`).
- Für Zeilenumbrüche doppelte Anführungszeichen und `\n`; dann braucht ein Text-Escape zwei Backslashes (`\\{`).
- Kommentare (`#`) sind erwünscht.

### Schlüsselkonventionen

`<feature>.<area>.<name>`, kleingeschrieben, Wörter mit `-` getrennt:

| Teil | Regel |
|---|---|
| `<feature>` | Ordnername (`friends`, `chat`, `clan`, `essentials`, …). Gemeinsame Texte: `common.*`, i18n-Admin-Texte: `i18n.*` |
| `<area>` | Befehl oder Situation: `help`, `argument`, `request`, `list`, `info`, `remove`, `notify`, `admin`, `menu`, … (wo vorhanden, der Name des Unterbefehls) |
| `<name>` | was der Text ist, nicht was er sagt: `already-friends`, `empty`, `title`, `entry-online` |

- Paare, die beide Seiten sehen, enden auf `-executor` / `-target`.
- Buttons und ihre Hover: `accept-button`, `accept-hover`.
- Hilfe: `<feature>.help.<subcommand>` und `<feature>.help.title`; Admin-Aktionen: `<feature>.admin.help.<action>`.
- Ein Schlüssel pro vollständiger Nachricht (inklusive Präfix). Nachrichten nur dann aus mehreren Schlüsseln zusammensetzen, wenn ein Teil ein Button oder Hover ist.

---

## Textformat

Das Format ist **kein MiniMessage**, sondern ein eigener Parser mit ICU-artigen Platzhaltern und den Farben von surf-api als Tags. Parsen schlägt nie fehl: Fehlerhaftes bleibt wörtlich stehen und wird vom Test `TranslationFilesTest` gemeldet.

| Schreibweise | Bedeutung |
|---|---|
| `<prefix/>` `<info-prefix/>` `<success-prefix/>` `<warning-prefix/>` `<error-prefix/>` | die Präfixe von surf-api (`appendInfoPrefix()` usw.) |
| `<primary>…</primary>` `<secondary>` `<info>` `<note>` `<success>` `<warning>` `<error>` `<key>` `<var>` `<spacer>` `<dark>` | die Farben von `primary(…)` … sowie `variableKey` (`key`), `variableValue` (`var`), `spacer`, `darkSpacer` (`dark`); die innerste Farbe gewinnt |
| `<bold>` `<italic>` `<underlined>` `<strikethrough>` | Dekorationen, addieren sich zur Farbe |
| `<smallcaps>…</smallcaps>` | Text in Kapitälchen (`toSmallCaps()` von surf-api); normal schreiben: `Freunde` |
| `{player}` | Platzhalter; Name aus Buchstabe oder `_`, gefolgt von Buchstaben, Ziffern, `_`, `.`, `-` |
| `{count, plural, one {# Anfrage} other {# Anfragen}}` | Plural nach CLDR-Regeln der Sprache; `#` ist die formatierte Zahl (`1.000` / `1,000`); Selektoren `zero one two few many other` und exakt `=0`, `=1`; `other` ist Pflicht |
| `\<` `\{` `\}` `\\` | wörtliches `<`, `{`, `}`, `\` |
| Zeilenumbruch | neue Zeile im Chat (die nächste Zeile beginnt wieder mit ihrem Präfix) |

Unbekannte Tags bleiben wörtlich stehen.

### Platzhalterwerte

| Typ | Verhalten |
|---|---|
| `Component` (Anzeigenamen, Buttons) | wird **unverändert** eingesetzt und übernimmt die umgebende Farbe nicht. Deshalb schließt der Text oben `</error>` vor `{player}`. |
| `Number` | wird für die Sprache formatiert und kann einen Plural steuern |
| alles andere | `toString()` als reiner Text, übernimmt die umgebende Farbe (`<var>{name}</var>`) |

---

## Im Code

Paket `dev.slne.surf.core.core.client.i18n`:

```kotlin
// Empfänger als UUID bekannt (Spieler auf diesem Server)
SurfTranslations.translate(uuid, "friends.notify.online", "player" to displayName)
val language = SurfTranslations.language(uuid)

// Empfänger ist eine Audience (Player, CommandSender, Konsole)
sender.sendTranslated("friends.remove.not-friends")
val component = sender.translate("common.command.player-not-found")
val lang = sender.language()

// Sprache bereits bekannt
SurfTranslations.translate(language, "friends.request.self")
SurfTranslations.translator.raw(key, language)   // reiner Text ohne Rendern (z. B. Datumsmuster)
```

| Funktion | Bedeutung |
|---|---|
| `SurfTranslations.translate(language: String, key, vararg Pair<String, Any?>): Component` | Text in einer Sprache |
| `SurfTranslations.translate(uuid: UUID, key, vararg Pair<String, Any?>): Component` | Text in der Sprache des Spielers |
| `SurfTranslations.language(uuid): String` | Sprache des Spielers |
| `Audience.translate(key, vararg …)`, `Audience.sendTranslated(key, vararg …)`, `Audience.language()` | dasselbe für eine Audience; ohne UUID zählt die Locale, sonst Deutsch |
| `SurfTranslations.translator.raw(key, language): String` | gespeicherter Text ohne Parsen, mit Fallback |

{% hint style="info" %}
Baue eine Nachricht **pro Empfänger**, nie einmal für mehrere Spieler. Funktionen, die eine Nachricht bauen, nehmen die UUID des Empfängers oder einen `language: String`-Parameter.
{% endhint %}

### Buttons, Hover und Klicks

Sie lassen sich nicht im Text schreiben. Übersetze den Button als eigenen Schlüssel und übergib ihn als Component-Platzhalter:

```kotlin
SurfTranslations.translate(
    language, "friends.request.already-received",
    "player" to target.displayName(),
    "accept" to SurfTranslations.translate(language, "friends.request.accept-button")
        .clickEvent(ClickEvent.runCommand("/friend accept ${target.username}")),
)
```

Ein Hover ist `.hoverEvent(SurfTranslations.translate(language, "…-hover", …))`.

### Listen und Maps

Die YAML-Datei bleibt eine flache Map, ohne YAML-Listen oder -Maps. Baue die Liste im Code mit den Helfern aus surf-api (`dev.slne.surf.api.core.messages`) und setze sie als **einen** Component-Platzhalter ein. Jedes Element kommt aus einem eigenen Schlüssel, der Rahmen aus einem anderen:

| Helfer | Ergebnis |
|---|---|
| `Iterable<E>.joinToComponent(formatter: (E) -> Component)` | Elemente mit `, ` getrennt |
| `Iterable<E>.joinToComponentNewLine(linePrefix: Component = PREFIX, formatter)` | ein Element pro Zeile, mit Präfix und `—` |
| `Map<K, V>.joinToComponent(keyFormatter, valueFormatter, linePrefix = PREFIX, keyValueSeparator = MAP_SEPARATOR)` | ein Eintrag pro Zeile, Schlüssel und Wert getrennt |
| im Builder: `appendCollection(collection, formatter)`, `appendCollectionNewLine(collection, linePrefix, formatter)`, `appendMap(map, keyFormatter, valueFormatter, …)` | dasselbe innerhalb von `buildText { … }` |

```yaml
network.list.header: '<info-prefix/><info>Es sind derzeit </info><var>{count}</var><info> Spieler auf dem Netzwerk online:</info>{servers}'
network.list.entry: '<var>{server}</var><info> (</info><var>{count}</var><info>): </info>{players}'
```

```kotlin
val servers = groups.entries.joinToComponentNewLine(INFO_PREFIX) { (server, list) ->
    SurfTranslations.translate(
        language, "network.list.entry",
        "server" to server,
        "count" to list.size,
        "players" to list.joinToComponent { playerName(it.name) },
    )
}
audience.sendTranslated("network.list.header", "count" to players.size, "servers" to servers)
```

Schreibe keine eigenen Join-Schleifen.

### Seiten, Bestätigungen, Datum und Dauer

| Funktion | Verwendung |
|---|---|
| `translatedPagination(language) { … }` | `Pagination` mit übersetzten Seiten-Buttons; konfiguriert wie `Pagination { … }` |
| `unknownPageMessage(language, page, size, perPage = …): Component?` | Fehlermeldung für eine Seite hinter der letzten, sonst `null`; vor dem Rendern prüfen |
| `translatedConfirmation(language, question: Component, warning: String, click: ClickEvent<*>)` | Warnpräfix, Frage und Bestätigungs-Button (`common.confirmation.*`) |
| `OffsetDateTime.formatDateTime(language)` | Datum mit dem Muster aus `common.time.date-time-pattern` |
| `Duration.formatDuration(language)` | Tage, Stunden, Minuten (`common.time.*`) als Component |

### Befehle

- **Hilfe** (`CommandHelp`, `HelpEntry`) und **Admin-Aktionen** (`PaperAdminAction(…, description)`): den Schlüssel statt des Textes eintragen (`"friends.help.add"`). Ein bekannter Schlüssel wird für den Absender übersetzt, alles andere wird wörtlich angezeigt. Diese Texte dürfen keine Tags und Platzhalter enthalten.
- **Fehlschläge:** `failCommand(sender.translate(key))`; gemeinsame Befehle geben `failure(component)` zurück.
- **Argumentfehler:** den Schlüssel ins Argument geben und in `parse` mit dem Absender übersetzen.
- Gemeinsame Befehlstexte liegen unter `common.command.*`.

### Menü- und Inventartitel

Titel sind normale Schlüssel (`<feature>.<area>.title`) und werden beim Öffnen in der Sprache des Spielers gerendert:

{% tabs %}
{% tab title="Paper" %}
```kotlin
player.openInventory(Bukkit.createInventory(player, 54, player.translate("essentials.trash.title")))
```
{% endtab %}

{% tab title="Minestom" %}
```kotlin
onOpen {
    modifyConfig { title(SurfTranslations.translate(player.language(), "settings.menu.title")) }
}
```
{% endtab %}
{% endtabs %}

---

## Sprache des Spielers

| Schritt | Regel |
|---|---|
| 1. Einstellung | `SettingKeys.LANGUAGE_OVERRIDE` (Setting `language:override`, Enum `LanguageOverride`: `AUTO`, `DE`, `EN`), im Menü `/settings` |
| 2. Client | bei `AUTO`: Client-Locale `de_*` → `de`, alles andere → `en` (`Languages.ofLocale`) |
| 3. ohne Locale | Deutsch (`Languages.FALLBACK`); Konsolen und Command-Blöcke bekommen Deutsch |

Unterstützte Sprachen: `Languages.SUPPORTED = [de, en]`.

**Fallback beim Nachschlagen:** Sprache des Spielers → Deutsch → der Schlüssel selbst. Ein fehlender Text erscheint im Spiel also als `friends.foo.bar`, statt einen Fehler zu werfen. Der Text wird mit Plural- und Zahlenregeln der Sprache gerendert, in der er gefunden wurde.

Fremde Plugins lesen die Einstellung über die Settings-API (`dev.slne.surf.core.api.settings`), z. B. `SurfSettingsApi.getCachedValueOrLoad(uuid, SettingKeys.LANGUAGE_OVERRIDE)`. `LanguageOverride.language` ist `"de"`, `"en"` oder `null` (bei `AUTO`, dann zählt die Client-Locale).

---

## Tests

- `TestTranslations.load()` in einem `@BeforeEach` (Tests in core-client), dann mit einer Sprache rendern.
- `./gradlew :surf-core-core-common:test`: `TranslationFilesTest` schlägt fehl bei einer fehlenden Sprache, einem Schlüssel in nur einer Sprache, unterschiedlichen Platzhaltern zwischen den Sprachen, einem Schlüssel, der nicht mit `<feature>.` beginnt, oder einem fehlerhaften Text.

### Checkliste pro Feature

- [ ] `i18n/<feature>/de.yml` und `en.yml` mit allen Texten des Features
- [ ] keine Spielertexte als String-Literal im Code des Features (Log-Texte englisch)
- [ ] jede Nachricht in der Sprache ihres Empfängers gerendert
- [ ] Hilfe-Titel/-Beschreibungen und Admin-Beschreibungen sind Schlüssel
- [ ] `./gradlew :surf-core-core-common:test` und die Tests des Features grün
