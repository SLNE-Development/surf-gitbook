---
description: >-
  Der Admin-Befehl /surfcore (Paper, Minestom) und /surfcorevelocity (Velocity):
  Aufbau, Grundregeln und Übersicht aller Features mit ihren Aktionen.
icon: terminal
---

# Team & Administration

Alle Verwaltungs-, Wartungs- und Debug-Aktionen von surf-core liegen unter **einem** Befehl pro Plattform:

| Plattform | Befehl | Permission für den Befehl |
| --- | --- | --- |
| Paper, Minestom | `/surfcore <feature> <action> [arguments]` | `surf.core.admin` |
| Velocity | `/surfcorevelocity <feature> <action> [arguments]` | `surf.core.admin` |

Der Proxy-Befehl heißt bewusst anders: Hätte er denselben Namen wie der Backend-Befehl, würde im Spiel immer der Befehl des Backends ausgeführt.

{% hint style="info" %}
Für jede Aktion brauchst du **zwei** Permissions: `surf.core.admin` für den Befehl selbst und die Permission der Aktion (meist `surf.core.admin.<feature>.<action>`). Die vollständige Liste aller Nodes steht in der [Permission-Referenz](../berechtigungen/README.md), Gruppen-Empfehlungen in [LuckPerms](../berechtigungen/luckperms.md).
{% endhint %}

## So funktioniert der Befehl

* `/surfcore` ohne Argumente zeigt die Features, die du auf diesem Server verwalten darfst.
* `/surfcore <feature>` zeigt die Aktionen dieses Features mit Argumenten und Beschreibung.
* Features und Aktionen, für die dir die Permission fehlt, werden weder angezeigt noch vorgeschlagen.
* Jeder Server registriert nur die Features, die auf ihm laufen. Ein per [Feature-Switch](konfiguration.md#feature-switches) abgeschaltetes Feature fehlt deshalb auch unter `/surfcore`.
* Aktionen, die keinen Spieler brauchen (Reloads, Neuberechnungen, Warteschlangen, Konfiguration), kannst du auch über die Konsole ausführen.
* Spieler-Argumente schlagen nur Spieler vor, die du sehen darfst; unsichtbare (Vanish) Spieler verhalten sich für dich sonst wie offline.

## Features im Überblick

| Feature | Paper | Minestom | Velocity | Seite |
| --- | :---: | :---: | :---: | --- |
| `core` | ✓ | ✓ | ✓ | [Core & Netzwerk](befehle/core-und-netzwerk.md) |
| `network` | ✓ | ✓ | – | [Core & Netzwerk](befehle/core-und-netzwerk.md) |
| `config` | ✓ | ✓ | ✓ | [Konfiguration](konfiguration.md) |
| `i18n` | ✓ | ✓ | ✓ | [Übersetzungen](uebersetzungen.md) |
| `join` | ✓ | – | ✓ | [Zugang](zugang.md) |
| `maintenance` | – | – | ✓ | [Zugang](zugang.md) |
| `discord-link` | ✓ | – | – | [Zugang](zugang.md) |
| `commandcontrol` | ✓ | – | – | [Commandcontrol](commandcontrol.md) |
| `chat` | ✓ | ✓ | – | [Chat-Moderation](befehle/chat.md) |
| `vanish` | ✓ | – | – | [Vanish](befehle/vanish.md) |
| `essentials` | ✓ | ✓ | – | [Essentials](befehle/essentials.md) |
| `queue` | ✓ | ✓ | ✓ | [Warteschlangen](befehle/queue.md) |
| `clan`, `friends`, `playtime`, `settings` | ✓ | ✓ | teils | [Community-Features](befehle/community.md) |
| `nametag`, `tab`, `contentcreator`, `minimap`, `bitmap` | ✓ | ✓ | – | [Darstellung & Integrationen](befehle/darstellung.md) |
| `connection` | – | – | ✓ | [Darstellung & Integrationen](befehle/darstellung.md) |

Auf Velocity gibt es von `clan` nur `reload`, von `settings` nur `refresh` und `list`.

## Kurzbefehle

Ein paar Team-Werkzeuge, die im Spiel ständig gebraucht werden, gibt es zusätzlich als kurzen Top-Level-Befehl: `/vanish` (`/v`), `/teamchat` (`/tc`), `/fly`, `/heal` und `/restart`. Details und die übrigen Team-Befehle mit eigenem Root stehen unter [Kurzbefehle](shortcuts.md).

## Weiter

* [Konfiguration](konfiguration.md) – Config-Store mit `/surfcore config`, Feature-Switches
* [Übersetzungen](uebersetzungen.md) – Texte live ändern mit `/surfcore i18n`
* [Commandcontrol](commandcontrol.md) – welche Befehle Spieler sehen und ausführen dürfen
* [Zugang](zugang.md) – Wartungsmodus, Whitelist, Discord-Verknüpfung, Spielerlimit
* [Spielerbefehle](../spieler/README.md) – alle Befehle für normale Spieler
