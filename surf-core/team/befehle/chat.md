---
description: >-
  Chat-Moderation mit /surfcore chat: Teamchat, Mitlesen privater Nachrichten,
  Slowchat, Chatverlauf durchsuchen und den Chat pro Server abschalten.
icon: comments
---

# Chat-Moderation

`/surfcore chat` gibt es auf **Paper** und **Minestom**. Der Teamchat hat zusätzlich den Kurzbefehl `/teamchat` (`/tc`), siehe [Kurzbefehle](../shortcuts.md).

## Team-Werkzeuge

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore chat teamchat` | `<message>` | `surf.core.team.teamchat` | Sendet eine Nachricht an alle Teammitglieder im Netzwerk |
| `/surfcore chat spy add` | `<player>` | `surf.core.team.spy` | Liest die privaten Nachrichten eines Spielers mit (netzwerkweit) |
| `/surfcore chat spy remove` | `<player>` | `surf.core.team.spy` | Beendet das Mitlesen bei einem Spieler (auch wenn er offline ist) |
| `/surfcore chat spy clear` | – | `surf.core.team.spy` | Beendet das Mitlesen bei allen Spielern |
| `/surfcore chat slowchat info` | – | `surf.core.team.slowchat` | Zeigt, ob der Slowchat aktiv ist |
| `/surfcore chat slowchat toggle` | `[on\|off]` | `surf.core.team.slowchat` | Schaltet den Slowchat an oder aus (ohne Argument: umschalten) |

`teamchat` und `spy` kannst du nur als Spieler ausführen. Teamchat-Nachrichten empfängt jeder mit `surf.core.team.teamchat`.

## Verwaltung

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore chat reload` | – | `surf.core.admin.chat.reload` | Lädt die Chat-Konfiguration neu |
| `/surfcore chat lookup` | `[--filter value ...]` | `surf.core.admin.chat.lookup` | Durchsucht den Chatverlauf |
| `/surfcore chat filters` | `[page]` | `surf.core.admin.chat.lookup` | Erklärt die Filter von `lookup` |
| `/surfcore chat status` | – | `surf.core.admin.chat.status` | Zeigt, ob der Chat auf diesem Server aktiv ist |
| `/surfcore chat toggle` | `<on\|off>` | `surf.core.admin.chat.toggle` | Schaltet den Chat auf diesem Server an oder aus |
| `/surfcore chat servers` | `[page]` | `surf.core.admin.chat.servers` | Zeigt den Chat-Status aller Server |

### Chatverlauf durchsuchen

`lookup` nimmt beliebig viele Filter der Form `--filter wert`. Filter-Namen und Werte werden per Tab vervollständigt:

`--sender`, `--receiver`, `--deletedBy` (Spieler), `--type`, `--range`, `--server`, `--message`, `--deleted`, `--messageUuid`, `--limit`, `--page`.

```
/surfcore chat lookup --sender Steve --server lobby01 --limit 20
```

Ein unbekannter Spielername bei `--sender`, `--receiver` oder `--deletedBy` bricht die Suche mit „Spieler nicht gefunden“ ab. Die Bedeutung jedes Filters zeigt `/surfcore chat filters`.

## Permissions im Chat

| Permission | Wirkung |
| --- | --- |
| `surf.core.chat.delete` | Löschen-Button an Chatnachrichten |
| `surf.core.chat.teleport` | `[TP]`-Button vor dem Namen des Absenders im Chat und im PM-Spy |
| `surf.core.chat.bypass.filter` | Umgeht die Chatfilter |
| `surf.core.chat.bypass.disabling` | Darf schreiben, wenn der Chat ab einer bestimmten Spielerzahl automatisch abgeschaltet ist |
| `surf.core.chat.bypass.functionality` | Darf schreiben, wenn der Chat mit `/surfcore chat toggle off` abgeschaltet ist |
| `surf.core.chat.bypass.spy` | Kann nicht mitgelesen werden (`spy add` wird abgelehnt) |
| `surf.core.chat.bypass.slowchat` | Umgeht den Slowchat |
| `surf.core.chat.ignore.exempt` | Kann nicht ignoriert werden |
| `surf.core.chat.connection.always-show` | Sieht alle Join- und Quit-Nachrichten |
| `surf.core.chat.notify.slowchat` | Wird über Slowchat-Änderungen informiert |
| `surf.core.chat.notify.functionality` | Wird informiert, wenn der Chat auf dem eigenen Server an- oder abgeschaltet wird |
| `surf.core.chat.notify.deletion` | Wird über gelöschte Nachrichten informiert |
| `surf.core.chat.notify.moderation` | Bekommt Hinweise der automatischen Moderation |

Die vollständige Liste steht in der [Permission-Referenz](../../berechtigungen/README.md). Die Chat-API für Entwickler ist im Space [surf-chat](../../../surf-chat/README.md) beschrieben.
