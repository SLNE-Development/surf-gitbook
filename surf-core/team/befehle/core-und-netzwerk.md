---
description: >-
  Die Aktionen der Features core und network: Server-Konfiguration, Spieler-Caches,
  Netzwerk-Übersicht, Spieler verschieben und Services verwalten.
icon: network-wired
---

# Core & Netzwerk

## `/surfcore core` (Paper, Minestom)

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore core reload` | – | `surf.core.admin.core.reload` | Lädt die Server-Konfiguration (`config.yml`) neu |
| `/surfcore core clearplayercache` | – | `surf.core.admin.core.clearplayercache` | Leert die Spieler-Caches und synchronisiert alle Server neu |
| `/surfcore core testsend` | `server\|proxy <target>` | `surf.core.admin.core.testsend` | Testet das Senden mit Rückmeldung auf einen Server oder Proxy |

## `/surfcorevelocity core` (Velocity)

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcorevelocity core version` | – | `surf.core.admin.core.version` | Zeigt die Version von surf-core auf diesem Proxy |
| `/surfcorevelocity core statusmessages` | – | `surf.core.admin.core.statusmessages` | Schaltet die Service-Statusnachrichten für dich an oder aus |
| `/surfcorevelocity core players` | – | `surf.core.admin.core.players` | Zeigt alle Spieler im Netzwerk |
| `/surfcorevelocity core player` | `find\|info <player>` | `surf.core.admin.core.player` | Sucht einen Spieler oder zeigt seine Daten |
| `/surfcorevelocity core player notify` | `<player> <message> [--moderation\|--system\|--warn]` | `surf.core.admin.core.player` | Sendet einem Spieler eine Benachrichtigung |
| `/surfcorevelocity core services` | – | `surf.core.admin.core.services` | Zeigt alle Server im Netzwerk |
| `/surfcorevelocity core service` | `info\|shutdown\|sudo <service> [reason\|command]` | `surf.core.admin.core.service` | Zeigt einen Server, fährt ihn herunter (`shutdown … [reason]`) oder führt einen Befehl darauf aus (`sudo … <command>`) |

`<message>`, `[reason]` und `<command>` sind Text-Argumente: Mehrere Wörter setzt du in Anführungszeichen, z. B. `/surfcorevelocity core service sudo lobby01 "say Hallo"`.

## `/surfcore network` (Paper, Minestom)

Die Netzwerk-Aktionen nutzen eigene Nodes unter `surf.core.command.*`. Für den Befehl brauchst du trotzdem zusätzlich `surf.core.admin`.

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore network list` | – | `surf.core.command.networklist` | Zeigt alle Spieler im Netzwerk |
| `/surfcore network info` | `[player <player>\|server <server>]` | `surf.core.command.info` | Zeigt Informationen über das Netzwerk, einen Spieler oder einen Server |
| `/surfcore network send` | `player <player> <server>` \| `server <server> <target>` \| `all <target>` \| `current <target>` | `surf.core.command.networksend` | Sendet Spieler auf einen anderen Server |
| `/surfcore network server` | `<server>` | `surf.core.command.networkserver` | Verbindet dich mit einem Server |
| `/surfcore network maxplayers` | `<server> <max>` | `surf.core.command.nservermaxplayers` | Setzt die maximale Spieleranzahl eines Servers |
| `/surfcore network lastseen` | `<player>` | `surf.core.command.lastseen` | Zeigt, wann ein Spieler zuletzt online war |
| `/surfcore network broadcast` | `<message>` | `surf.core.command.networkbroadcast` | Sendet eine Nachricht an alle Spieler im Netzwerk |
| `/surfcore network teleport` | `<player>` | `surf.core.command.networkteleport` | Teleportiert dich zu einem Spieler im Netzwerk |

`network info player` und `network info server` prüfen zusätzlich `surf.core.command.info.player` bzw. `surf.core.command.info.server`.

{% hint style="info" %}
Das Spielerlimit eines Servers kannst du auch mit `/surfcore join maxplayers <amount> [server]` setzen (Permission `surf.core.admin.maxplayers`), siehe [Zugang](../zugang.md#spielerlimit).
{% endhint %}

## Weitere Permissions

| Permission | Wirkung |
| --- | --- |
| `surf.core.servernotify` | Wird im Spiel informiert, wenn Server starten oder stoppen |
| `surf.core.whereamijoin` | Bekommt beim Join automatisch die Ausgabe von `/whereami` |
| `surf.core.bypassmaxplayers` | Darf volle Server betreten |
