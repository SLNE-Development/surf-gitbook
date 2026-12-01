---
description: >-
  Permission-Nodes von Admin-Befehl, Core, Hub, Netzwerk, Logins, Join-Gates, Wartung, Discord-Link, Premium, Konfiguration, Übersetzungen und Commandcontrol.
icon: server
---

# Kern, Netzwerk und Zugang

57 Nodes. Default überall: Paper `op`, Velocity und Minestom keiner (siehe [Registrierung und Default](README.md#registrierung-und-default)). Für Aktionen unter `/surfcore` bzw. `/surfcorevelocity` brauchst du zusätzlich `surf.core.admin`.

## Admin (1)

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.admin` | `/surfcore`, `/surfcorevelocity` | Admin-Befehl überhaupt sehen; jede Aktion braucht zusätzlich ihren eigenen Node |

## Core (9)

| Node | Wofür | Plattform |
| --- | --- | --- |
| `surf.core.admin.core.reload` | `/surfcore core reload` | Paper, Minestom |
| `surf.core.admin.core.clearplayercache` | `/surfcore core clearplayercache` | Paper, Minestom |
| `surf.core.admin.core.testsend` | `/surfcore core testsend` | Paper, Minestom |
| `surf.core.admin.core.version` | `/surfcorevelocity core version` | Velocity |
| `surf.core.admin.core.statusmessages` | `/surfcorevelocity core statusmessages` | Velocity |
| `surf.core.admin.core.players` | `/surfcorevelocity core players` | Velocity |
| `surf.core.admin.core.player` | `/surfcorevelocity core player …` | Velocity |
| `surf.core.admin.core.services` | `/surfcorevelocity core services` | Velocity |
| `surf.core.admin.core.service` | `/surfcorevelocity core service …` | Velocity |

## Hub (3)

Paper und Minestom.

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.command.hub` | `/hub` (`/lobby`, `/l`) | Spielerbefehl |
| `surf.core.command.whereami` | `/whereami` | Spielerbefehl |
| `surf.core.whereamijoin` | Join | zeigt die `/whereami`-Ausgabe bei jedem Join |

## Network (10)

Aktionen unter `/surfcore network` (Paper und Minestom). Die Nodes liegen unter `surf.core.command`, sind aber Admin-Aktionen und brauchen `surf.core.admin`.

| Node | Wofür |
| --- | --- |
| `surf.core.command.networklist` | `/surfcore network list` |
| `surf.core.command.info` | `/surfcore network info` |
| `surf.core.command.info.player` | `/surfcore network info player <player>` |
| `surf.core.command.info.server` | `/surfcore network info server <server>` |
| `surf.core.command.networksend` | `/surfcore network send …` |
| `surf.core.command.networkserver` | `/surfcore network server <server>` (Server-Auswahl zusätzlich über `surf.core.server.<name>` bzw. `surf.core.server.*`) |
| `surf.core.command.nservermaxplayers` | `/surfcore network maxplayers …` |
| `surf.core.command.lastseen` | `/surfcore network lastseen <player>` |
| `surf.core.command.networkbroadcast` | `/surfcore network broadcast …` |
| `surf.core.command.networkteleport` | `/surfcore network teleport <player>` |

## Player (3)

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.bypassmaxplayers` | Join-Gate für volle Server | betritt volle Server |
| `surf.core.bypass` | Login (Velocity) | darf sich über eine gesperrte Domain einloggen; bekommt eine Warnung statt eines Kicks |
| `surf.core.team` | Login (Velocity) | darf sich über die Team-Domain einloggen |

## Server (1)

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.servernotify` | Benachrichtigung (Paper, Minestom) | bekommt im Spiel eine Meldung, wenn Server starten, online gehen oder stoppen |

## Join (2)

Siehe [Zugang](../team/zugang.md).

| Node | Wofür |
| --- | --- |
| `surf.core.admin.maxplayers` | `/surfcore join maxplayers <amount> [server]` (Paper) |
| `surf.core.admin.join.requirements` | `/surfcore join requirements` (Paper), `/surfcorevelocity join requirements` |

## Maintenance (7)

Join-Gate `maintenance` und `/surfcorevelocity maintenance` (Velocity).

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.maintenance.bypass` | Join-Gate | betritt Netzwerk und Server in Wartung und wird nicht gekickt |
| `surf.core.admin.maintenance.enable` | `/surfcorevelocity maintenance enable [countdown]` | |
| `surf.core.admin.maintenance.disable` | `/surfcorevelocity maintenance disable` | |
| `surf.core.admin.maintenance.status` | `/surfcorevelocity maintenance status` | |
| `surf.core.admin.maintenance.kick` | `/surfcorevelocity maintenance kick` | |
| `surf.core.admin.maintenance.cancel` | `/surfcorevelocity maintenance cancel` | |
| `surf.core.admin.maintenance.server` | `/surfcorevelocity maintenance server <enable\|disable\|status\|kick\|cancel> <server> [countdown]` | Wartung eines einzelnen Servers |

## Discord-Link (5)

Join-Gate `discord-link` und `/surfcore discord-link` (Paper).

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.discordlink.bypass` | Join-Gate | betritt den Server ohne verknüpften Discord-Account bzw. ohne Discord-Mitgliedschaft |
| `surf.core.admin.discordlink.enable` | `/surfcore discord-link enable` | |
| `surf.core.admin.discordlink.disable` | `/surfcore discord-link disable` | |
| `surf.core.admin.discordlink.status` | `/surfcore discord-link status` | |
| `surf.core.admin.discordlink.membership` | `/surfcore discord-link membership` | |

## Premium (2)

Velocity.

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.command.premium` | `/premium` | eigene Premium- und Prioritätsvorteile |
| `surf.core.team.premium.others` | `/premium <player>` | Vorteile eines anderen Spielers |

## Config (5)

`/surfcore config` und `/surfcorevelocity config`, auf allen Plattformen gleich. Siehe [Konfiguration](../team/konfiguration.md).

| Node | Wofür |
| --- | --- |
| `surf.core.admin.config.get` | `… config get` |
| `surf.core.admin.config.set` | `… config set` |
| `surf.core.admin.config.reset` | `… config reset` |
| `surf.core.admin.config.export` | `… config export` |
| `surf.core.admin.config.import` | `… config import` |

## I18n (2)

`/surfcore i18n` und `/surfcorevelocity i18n`. Siehe [Übersetzungen](../team/uebersetzungen.md).

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.admin.i18n.reload` | `… i18n reload` | jeder Server lädt alle Texte neu |
| `surf.core.admin.i18n.set` | `… i18n set` | ändert einen Text auf allen Servern |

## Commandcontrol (7)

Paper. Siehe [Commandcontrol](../team/commandcontrol.md). Die Permissions der einzelnen Gruppen stehen in der Datenbank und werden beim Laden registriert (siehe [Dynamische Nodes](README.md#dynamische-nodes)).

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.commandcontrol.bypass` | Befehlsfilter | sieht und benutzt alle Befehle; Commandcontrol filtert nichts |
| `surf.core.admin.commandcontrol.list` | `/surfcore commandcontrol list` | |
| `surf.core.admin.commandcontrol.set` | `/surfcore commandcontrol set` | |
| `surf.core.admin.commandcontrol.add` | `/surfcore commandcontrol add` | |
| `surf.core.admin.commandcontrol.remove` | `/surfcore commandcontrol remove` | |
| `surf.core.admin.commandcontrol.delete` | `/surfcore commandcontrol delete` | |
| `surf.core.admin.commandcontrol.reload` | `/surfcore commandcontrol reload` | |
