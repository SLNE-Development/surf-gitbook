---
description: >-
  Konfiguration aller Features über den Config-Store: Werte anzeigen, setzen,
  zurücksetzen, exportieren und importieren mit /surfcore config, plus Feature-Switches.
icon: sliders
---

# Konfiguration

Die Konfiguration aller Features liegt zentral in der Datenbank (Config-Store) und wird vom Microservice verwaltet. Es gibt keine YAML-Konfigurationsdateien pro Server, die du bearbeiten musst: Du änderst Werte im Spiel oder in der Konsole, und jeder betroffene Server übernimmt sie zur Laufzeit.

Technische Details (Tabelle, Auflösung, Schreiben von außen) stehen in [Config-Store für Entwickler](../entwickler/config-store.md).

## Befehle

`/surfcore config …` auf Paper und Minestom, `/surfcorevelocity config …` auf Velocity. Alle Aktionen funktionieren auch in der Konsole.

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore config get` | `<feature> [path] [scope]` | `surf.core.admin.config.get` | Zeigt den wirksamen Wert auf diesem Server und alle Einträge, die den Pfad betreffen |
| `/surfcore config set` | `<feature> <path> <value> [scope]` | `surf.core.admin.config.set` | Setzt einen Wert (JSON oder Text) |
| `/surfcore config reset` | `<feature> <path> [scope]` | `surf.core.admin.config.reset` | Entfernt den Eintrag (und tiefere Einträge) in diesem Scope |
| `/surfcore config export` | `<feature> [scope]` | `surf.core.admin.config.export` | Schreibt die Konfiguration als YAML-Datei |
| `/surfcore config import` | `<feature> [scope]` | `surf.core.admin.config.import` | Liest die exportierte YAML-Datei wieder ein |

`<feature>` wird vorgeschlagen: alle Features, deren Konfiguration auf diesem Server registriert ist, plus `features` für die [Feature-Switches](#feature-switches).

### Scope

Der Scope steht **am Ende** des Befehls und legt fest, für welche Server ein Wert gilt:

| Flag | Scope | Gilt für |
| --- | --- | --- |
| `--global` (Standard) | `global` | alle Server |
| `--category <name>` | `category:<name>` | alle Server dieser Kategorie |
| `--server <name>` | `server:<name>` | genau diesen Server |

Ein Server sieht pro Feature: die Standardwerte aus dem Plugin, darüber alle `global`-Einträge, darüber die seiner Kategorie, darüber die seines Servernamens. Objekte werden Schlüssel für Schlüssel zusammengeführt, alle anderen Werte ersetzt.

### Pfade und Werte

* Ein **Pfad** ist ein Punkt-getrennter Weg in die Konfiguration des Features, z. B. `header` oder `config.spam-config.amount`. Bei Features mit mehreren Abschnitten beginnt der Pfad mit dem Abschnitt (siehe Tabelle unten).
* Ein **Wert** wird als JSON gelesen, wenn er gültiges JSON ist (`5`, `true`, `"text"`, `["a","b"]`, `{"a":1}`), sonst als Text. `set tab header <red>Hallo` speichert also den Text `<red>Hallo`.
* Läuft das Feature auf dem Server, auf dem du den Befehl ausführst, wird der Wert vorher gegen die Konfigurationsklasse geprüft. Ein Tippfehler oder ein falscher Typ wird dann abgelehnt, bevor er alle Server erreicht.
* Die genauen Schlüsselnamen eines Features siehst du mit `/surfcore config get <feature>`.

### Beispiele

```shell
# Wert ansehen (wirksam auf diesem Server, dazu alle gespeicherten Einträge)
/surfcore config get tab

# Tablist-Header für alle Server setzen
/surfcore config set tab header <red>Willkommen

# Abweichender Wert nur für die Lobby-Kategorie
/surfcore config set tab header <green>Lobby --category lobby

# Eintrag eines Servers entfernen, er erbt dann wieder von Kategorie/global
/surfcore config reset tab header --server lobby01
```

### Zurücksetzen

`reset` entfernt den Eintrag des Pfads und alle tieferen Einträge im angegebenen Scope und meldet, wie viele Einträge entfernt wurden. Im Scope `global` wird ein Schlüssel der obersten Ebene dabei wieder mit seinem Standardwert gespeichert.

### Export und Import

Für größere Änderungen:

1. `/surfcore config export <feature> [scope]` schreibt, was ein Server in diesem Scope sieht, nach `config-export/<feature>.yml` im Plugin-Ordner des Servers.
2. Bearbeite die Datei.
3. `/surfcore config import <feature> [scope]` setzt jeden Schlüssel der obersten Ebene, der sich vom aktuellen Stand unterscheidet. Ist nichts anders, meldet der Befehl „Nichts geändert.“

Import und Export lesen und schreiben die Datei auf dem Server, auf dem du den Befehl ausführst.

## Wann Änderungen greifen

* `set`, `reset` und `import` gehen an den Microservice. Er speichert die Änderung und kündigt sie auf dem Change-Bus an ([Change-Events](../entwickler/change-events.md)).
* Jeder Server, für den der Scope gilt, lädt die Einträge des Features neu und übernimmt sie **ohne Neustart** (z. B. wird die Tablist sofort neu gezeichnet). Server, für die der Scope nicht gilt, ignorieren die Änderung.
* Ein Server, der gerade nicht erreichbar ist, verpasst die Ankündigung und liest beim nächsten Start den vollständigen Stand.
* Startet ein Server ohne erreichbaren Microservice, nutzt er seine letzte lokale Kopie (`cache/config.json` im Plugin-Ordner) bzw. die Standardwerte und versucht es alle 30 Sekunden erneut.
* Was ein Server gerade tatsächlich verwendet, steht in `cache/effective/<feature>[.<abschnitt>].json` im Plugin-Ordner (nur zum Lesen).
* **Ausnahme:** Feature-Switches wirken erst nach einem Neustart des betroffenen Servers.

Die `reload`-Aktionen der einzelnen Features (`/surfcore tab reload` usw.) lesen die Werte auf diesem Server neu aus dem Config-Store. Du brauchst sie nur, wenn jemand die Datenbank direkt geändert hat, ohne eine Änderung anzukündigen.

## Vorhandene Konfigurationen

| Feature | Abschnitte | Plattform | Inhalt |
| --- | --- | --- | --- |
| `chat` | `config`, `ai-moderation` | Paper, Minestom | Chat-Einstellungen, automatische Moderation |
| `clan` | – | Paper, Minestom, Velocity | Clan-Einstellungen |
| `commandcontrol` | – | Paper | `allowSlashCommands`: öffnet alle `//…`-Befehle für alle (siehe [Commandcontrol](commandcontrol.md)) |
| `connection` | – | Velocity | Client-IDs und Adressen für die Verknüpfung von Twitch- und Discord-Konten |
| `contentcreator` | – | Paper, Minestom | Content-Creator-Anzeige |
| `core` | – | Velocity | Login-Domains |
| `discord-link` | – | Paper | `enabled`, `membershipRequired` (siehe [Zugang](zugang.md)) |
| `essentials` | `restart` | Paper | Ankündigungen des Neustart-Countdowns |
| `essentials` | `minestom` | Minestom | `spawn` und `instances`: Spawn-Positionen für `/spawn` |
| `maintenance` | – | Velocity | MOTD und Versionstext in der Serverliste während der Wartung |
| `minimap` | `config`, `xaero`, `journeymap`, `voxelmap` | Paper, Minestom | Einstellungen für Karten-Mods |
| `monitoring` | – | alle | Monitoring-Einstellungen |
| `nametag` | – | Paper, Minestom | Nametags |
| `playtime` | – | Paper, Minestom | Spielzeit und Streaks |
| `premium` | – | Velocity | Shop-Link, Gruppennamen, Tebex-Quelle |
| `queue` | `server` / `proxy` | Paper, Minestom / Velocity | Warteschlangen |
| `tab` | – | Paper, Minestom | Tablist |
| `vanish` | – | Paper | Vanish |
| `features` | – | alle | [Feature-Switches](#feature-switches) |

Ein Feature taucht unter `/surfcore config get` nur mit Standardwerten auf, wenn es auf dem Server registriert ist, auf dem du den Befehl ausführst. Für Velocity-Konfigurationen nutzt du deshalb `/surfcorevelocity config`.

{% hint style="warning" %}
Secrets (API-Keys, Tokens, Passwörter) gehören nie in den Config-Store. Sie werden aus Umgebungsvariablen gelesen, siehe [Umgebungsvariablen](../betrieb/umgebungsvariablen.md).
{% endhint %}

## Feature-Switches

Mit dem Pseudo-Feature `features` schaltest du ganze Features pro Server oder Kategorie ab. Schlüssel ist der Feature-Name, Wert `true` oder `false`:

```shell
/surfcore config set features tab false --server lobby01
/surfcore config reset features tab --server lobby01
```

* Die Entscheidung fällt beim Start. Eine Änderung wirkt erst nach einem **Neustart** des betroffenen Servers; die Bestätigung im Chat weist darauf hin.
* Ein abgeschaltetes Feature lädt nichts: keine Befehle, Listener, Tasks oder Konfigurationen. Es fehlt auch unter `/surfcore`.
* Ein Feature, dessen Abhängigkeit abgeschaltet ist, startet nicht und schreibt das ins Log.
* `core` und `config` lassen sich nicht abschalten. Alle anderen Features sind standardmäßig an.
* Als Wert sind nur `true` und `false` erlaubt.

Welche Features es gibt und wovon sie abhängen, steht in der [Feature-Übersicht](../ueberblick/features.md).
