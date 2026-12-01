---
description: >-
  Texte im Spiel live ändern mit /surfcore i18n: Sprachen, Schlüssel, Textformat,
  Reload und Fallback.
icon: language
---

# Übersetzungen

Jeder Text, den Spieler von surf-core sehen, ist ein **Übersetzungsschlüssel** mit einem deutschen und einem englischen Text. Die Texte liegen zentral in der Datenbank; eine Änderung gilt sofort auf allen Servern.

Konsolen- und Log-Texte, Befehlsnamen, Argumente und Permission-Nodes sind keine übersetzbaren Texte.

## Sprachen

| Sprache | Code |
| --- | --- |
| Deutsch | `de` (Standard und Fallback) |
| Englisch | `en` |

Welche Sprache ein Spieler sieht:

1. die Einstellung `language:override` (`AUTO`, `DE`, `EN`) in `/settings`, falls nicht `AUTO`,
2. sonst die Sprache seines Clients: `de_*` wird Deutsch, alles andere Englisch.

Konsole und Befehlsblöcke bekommen Deutsch.

### Fallback

Für einen Schlüssel wird gesucht: Sprache des Spielers → Deutsch → der Schlüssel selbst. Fehlt ein Text, siehst du im Spiel also den Schlüssel (z. B. `friends.foo.bar`) statt einer Fehlermeldung.

## Befehle

`/surfcore i18n …` auf Paper und Minestom, `/surfcorevelocity i18n …` auf Velocity. Die Wirkung ist auf allen Plattformen dieselbe: netzwerkweit.

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore i18n set` | `<language> <key> <text>` | `surf.core.admin.i18n.set` | Ändert einen Text auf allen Servern |
| `/surfcore i18n reload` | – | `surf.core.admin.i18n.reload` | Lädt alle Texte auf allen Servern neu |

### Text ändern

```shell
/surfcore i18n set de friends.request.already-friends <error-prefix/><error>Du bist schon mit </error>{player}<error> befreundet.</error>
```

* `<language>` schlägt `de` und `en` vor, `<key>` die passenden Schlüssel (bis zu 100 Vorschläge, beginnend mit deiner Eingabe).
* Der Text wird als bearbeitet gespeichert und auf allen Servern innerhalb weniger Augenblicke angezeigt. Ein bearbeiteter Text wird auch durch neue Plugin-Versionen nicht mehr überschrieben.
* Abgelehnt wird: eine unbekannte Sprache, ein unbekannter Schlüssel oder ein fehlerhafter Text (die Meldung nennt die Probleme).
* Weichen die Platzhalter vom Text der anderen Sprache ab, wird der Text trotzdem gespeichert, du bekommst aber eine Warnung.

{% hint style="info" %}
Es gibt keinen Befehl, um einen Text anzuzeigen oder auf den Standard zurückzusetzen. Den aktuellen Wortlaut eines Schlüssels findest du in den Sprachdateien `i18n/<feature>/de.yml` bzw. `en.yml` des Plugins ([GitHub](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/core/core-common/src/main/resources/i18n)). Zum Zurücksetzen setzt du den Standardtext von dort mit `i18n set` erneut.
{% endhint %}

### Neu laden

`/surfcore i18n reload` lädt die Texte auf diesem Server sofort neu und fordert alle anderen Server auf, dasselbe zu tun. Das brauchst du nur, wenn Texte direkt in der Datenbank geändert wurden, ohne die Änderung anzukündigen. Die Antwort nennt die Anzahl der geladenen Texte.

## Schlüssel

Schlüssel haben die Form `<feature>.<bereich>.<name>`, klein geschrieben, Wörter mit `-` getrennt, z. B. `friends.request.already-friends`. Gemeinsame Texte liegen unter `common.*`. Die Beschreibungen in den Hilfen von `/surfcore` sind ebenfalls Schlüssel (`<feature>.admin.help.<action>`).

Kick-Nachrichten der Join-Bedingungen findest du unter [Zugang](zugang.md#kick-nachrichten).

## Textformat

| Schreibweise | Bedeutung |
| --- | --- |
| `<info-prefix/>`, `<success-prefix/>`, `<warning-prefix/>`, `<error-prefix/>`, `<prefix/>` | die Standard-Präfixe |
| `<primary>…</primary>`, `<secondary>`, `<info>`, `<note>`, `<success>`, `<warning>`, `<error>`, `<key>`, `<var>`, `<spacer>`, `<dark>` | die Standardfarben; die innerste Farbe gewinnt |
| `<bold>`, `<italic>`, `<underlined>`, `<strikethrough>` | Formatierungen |
| `<smallcaps>…</smallcaps>` | Text in Kapitälchen (normal schreiben) |
| `{player}` | Platzhalter |
| `{count, plural, one {# Anfrage} other {# Anfragen}}` | Plural nach den Regeln der Sprache; `other` ist Pflicht |
| `\<`, `\{`, `\}`, `\\` | ein wörtliches `<`, `{`, `}`, `\` |

Ein Platzhalter mit einer Komponente (z. B. ein Spielername mit Farbe) übernimmt nicht die umgebende Farbe. Deshalb schließt der Text im Beispiel oben `</error>` vor `{player}`. Behalte die Platzhalter des Originaltexts bei.

Mehr zum Format und zur Verwendung im Code: [Übersetzungen für Entwickler](../entwickler/uebersetzungen.md).
