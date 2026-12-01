---
description: >-
  Wer das Netzwerk und einzelne Server betreten darf: Join-Bedingungen, Wartungsmodus,
  Whitelist, Discord-Verknüpfung und Spielerlimit.
icon: door-open
---

# Zugang

Ob ein Spieler das Netzwerk oder einen Server betreten darf, entscheiden **Join-Bedingungen** (Join-Requirements). Wartungsmodus, Whitelist, Discord-Verknüpfung, Neustart-Sperre und Spielerlimit sind alle solche Bedingungen. Wie Plugins eigene Bedingungen registrieren, steht unter [Join-Requirements für Entwickler](../entwickler/join-requirements.md).

## Reihenfolge der Prüfungen

Ein Spieler kommt nur durch, wenn **jede** Bedingung zustimmt. Lehnt eine ab, wird er mit dem Grund der **ersten** ablehnenden Bedingung abgewiesen (in der Reihenfolge, in der die Bedingungen registriert wurden). Wirft eine Bedingung einen Fehler, wird der Beitritt abgelehnt („konnte nicht geprüft werden“) und der Fehler geloggt.

| Wann | Wo | Geprüft werden |
| --- | --- | --- |
| Login ins Netzwerk | Proxy | die Bedingungen des Proxys |
| Jede Verbindung zu einem Server (erster Server und Wechsel) | erst der Proxy, dann der Ziel-Server | die Bedingungen des Proxys, dann die des Ziel-Servers |
| Spieler kommt auf einem Server an, den der Proxy nicht geprüft hat | der Server selbst | die Bedingungen des Servers |

* Der Proxy fragt den Ziel-Server über Redis. Antwortet dieser nicht innerhalb von 3 Sekunden, lässt der Proxy den Spieler durch und der Server prüft bei der Ankunft selbst.
* Ein Server, der einen Spieler zugelassen hat, prüft ihn bei seiner Ankunft innerhalb von 30 Sekunden nicht noch einmal.
* Ohne Proxy (z. B. ein einzelner Bauserver) prüft der Server immer selbst.
* Wird ein **Wechsel** abgelehnt, bleibt der Spieler auf seinem Server und sieht den Grund im Chat. Wird der **erste Server** abgelehnt, wird er mit dem Grund getrennt.

Welche Bedingungen ein Server hat, in Prüfreihenfolge:

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore join requirements` | – | `surf.core.admin.join.requirements` | Zeigt die Beitrittsbedingungen dieses Servers (Paper) |
| `/surfcorevelocity join requirements` | – | `surf.core.admin.join.requirements` | Zeigt die Beitrittsbedingungen des Proxys |

## Eingebaute Bedingungen

| Id | Plattform | Lehnt ab | Bypass |
| --- | --- | --- | --- |
| `maintenance` | Velocity | Login während der globalen Wartung; Verbindungen zu einem Server in Wartung | `surf.core.maintenance.bypass` |
| `whitelist` | Paper | Spieler, die nicht auf der Vanilla-Whitelist stehen, solange sie aktiv ist | Operatoren |
| `max-players` | Paper, Minestom | Spieler, solange der Server voll ist | `surf.core.bypassmaxplayers` |
| `restart` | Paper | alle, solange ein `/restart`-Countdown läuft oder der Neustart begonnen hat | – |
| `discord-link` | Paper | Spieler ohne verknüpften Discord-Account (und je nach Einstellung ohne Mitgliedschaft auf dem Discord-Server), auf Servern, auf denen die Bedingung aktiv ist | `surf.core.discordlink.bypass` |

Die Bedingungen gehören zum Feature `join`. Ist es auf einem Server per [Feature-Switch](konfiguration.md#feature-switches) abgeschaltet, prüft dort niemand; `maintenance` und `discord-link` hängen von `join` ab.

## Wartungsmodus

Der Wartungsmodus wird auf dem Proxy gesteuert, global oder pro Server.

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcorevelocity maintenance enable` | `[countdown]` | `surf.core.admin.maintenance.enable` | Aktiviert den globalen Wartungsmodus, optional nach einem Countdown |
| `/surfcorevelocity maintenance disable` | – | `surf.core.admin.maintenance.disable` | Deaktiviert den globalen Wartungsmodus |
| `/surfcorevelocity maintenance status` | – | `surf.core.admin.maintenance.status` | Zeigt den globalen Wartungsmodus |
| `/surfcorevelocity maintenance kick` | – | `surf.core.admin.maintenance.kick` | Kickt alle Spieler ohne Bypass aus dem Netzwerk |
| `/surfcorevelocity maintenance cancel` | – | `surf.core.admin.maintenance.cancel` | Bricht den globalen Wartungs-Countdown ab |
| `/surfcorevelocity maintenance server` | `enable\|disable\|status\|kick\|cancel <server> [countdown]` | `surf.core.admin.maintenance.server` | Dasselbe für einen einzelnen Server (`[countdown]` nur bei `enable`) |

* `[countdown]` ist eine Dauer wie `10s`, `5m`, `1h`, `2d` oder `1w`. Während des Countdowns wird die Restzeit im Netzwerk angekündigt.
* Wer `surf.core.maintenance.bypass` hat, kommt während der Wartung ins Netzwerk und auf Server in Wartung und wird nicht gekickt.
* MOTD und Versionstext, die die Serverliste während der globalen Wartung zeigt, stehen im Config-Store, Feature `maintenance` (`/surfcorevelocity config get maintenance`).
* Der Zustand selbst (global an/aus, Server in Wartung) liegt in Redis. Der Proxy hält zusätzlich eine lokale Kopie, mit der er Redis wieder befüllt, falls Redis den Zustand verloren hat. Ein Netzwerk in Wartung öffnet sich dadurch nicht versehentlich.

## Whitelist

Auf Paper gilt die normale Vanilla-Whitelist als Join-Bedingung `whitelist`: Ist sie aktiv, kommen nur Spieler auf der Whitelist und Operatoren auf den Server. Du verwaltest sie mit `/whitelist` (Permission `surf.core.admin.whitelist`).

## Discord-Verknüpfung

Die Bedingung `discord-link` (Paper) verlangt einen mit Minecraft verknüpften Discord-Account und optional die Mitgliedschaft auf dem Discord-Server. Sie ist auf jedem Server **aus**, bis du sie dort aktivierst.

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore discord-link enable` | – | `surf.core.admin.discordlink.enable` | Verlangt auf diesem Server einen verknüpften Discord-Account |
| `/surfcore discord-link disable` | – | `surf.core.admin.discordlink.disable` | Hebt die Discord-Verknüpfungspflicht auf diesem Server auf |
| `/surfcore discord-link membership` | `<on\|off>` | `surf.core.admin.discordlink.membership` | Verlangt zusätzlich die Mitgliedschaft auf dem Discord-Server |
| `/surfcore discord-link status` | – | `surf.core.admin.discordlink.status` | Zeigt, ob Verknüpfung und Mitgliedschaft hier verlangt werden |

Die Befehle schreiben die Config-Store-Werte `enabled` bzw. `membershipRequired` des Features `discord-link` im Scope `server:<dieser Server>`. Standard: `enabled = false`, `membershipRequired = true`. Für ganze Kategorien kannst du die Werte auch direkt setzen:

```shell
/surfcore config set discord-link enabled true --category survival
```

Spieler mit `surf.core.discordlink.bypass` werden nicht geprüft.

## Spielerlimit

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore join maxplayers` | `<amount> [server]` | `surf.core.admin.maxplayers` | Setzt die maximale Spieleranzahl eines Servers (ohne Server: dieser), Paper |
| `/surfcore network maxplayers` | `<server> <max>` | `surf.core.command.nservermaxplayers` | Setzt die maximale Spieleranzahl eines Servers, Paper und Minestom |

Die Bedingung `max-players` lehnt Spieler ab, solange der Server voll ist. Die eingebauten Voll-Prüfungen von Paper und Minestom lassen dagegen immer durch. Mit `surf.core.bypassmaxplayers` kommst du auch auf volle Server.

## Login-Domains (Velocity)

Über welche Domains man sich verbinden darf, steht im Config-Store, Feature `core` auf Velocity (`/surfcorevelocity config get core`).

| Permission | Wirkung |
| --- | --- |
| `surf.core.bypass` | Darf sich über eine gesperrte Domain einloggen (bekommt eine Warnung statt eines Kicks) |
| `surf.core.team` | Darf sich über die Team-Domain einloggen |

## Kick-Nachrichten

Die Gründe der Bedingungen sind Übersetzungsschlüssel und lassen sich mit [`/surfcore i18n set`](uebersetzungen.md) ändern. Ein Trennbildschirm besteht aus Titel (Text in Großbuchstaben), Grund und Fußzeile; fehlt eine eigene Fußzeile, wird `join.disconnect.retry-later` verwendet.

| Bedingung | Titel | Grund | Fußzeile |
| --- | --- | --- | --- |
| `maintenance` (global) | `maintenance.disconnect.network-title` | `maintenance.disconnect.network`, beim Start der Wartung `maintenance.disconnect.network-started` | `join.disconnect.retry-later` |
| `maintenance` (Server) | `maintenance.disconnect.server-title` | `maintenance.disconnect.server` | `join.disconnect.retry-later` |
| `whitelist` | `join.whitelist.title` | `join.whitelist.reason` | `join.whitelist.footer` |
| `max-players` | `join.max-players.title` | `join.max-players.reason` | `join.disconnect.retry-later` |
| `restart` | `essentials.restart.join-title` | `essentials.restart.join-reason` | `essentials.restart.join-footer` |
| `discord-link` (nicht verknüpft) | `discord-link.kick.not-linked-title` | `discord-link.kick.not-linked` | `discord-link.kick.support` |
| `discord-link` (kein Mitglied) | `discord-link.kick.not-member-title` | `discord-link.kick.not-member` | `discord-link.kick.support` |

### Sprache der Kick-Nachricht

* Verbindungen über den Proxy: in der Sprache des Spielers (Einstellung, sonst Client).
* Login ins Netzwerk: in der Sprache des Clients, falls er sie schon gemeldet hat, sonst Deutsch.
* Prüft ein Server einen Spieler selbst (ohne Proxy-Prüfung): Deutsch.
* Die allgemeine Meldung „konnte nicht geprüft werden“ ist immer Deutsch.
