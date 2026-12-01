---
description: >-
  Permission-Nodes von Chat, Clans, Freunden, Spielzeit, Profil, Einstellungen, Verknüpfungen, Vanish, Warteschlange, Tab, Nametags, Minimap, Content Creator, Bitmap und Todesnachrichten.
icon: users
---

# Community-Features

107 Nodes. Default überall: Paper `op`, Velocity und Minestom keiner (siehe [Registrierung und Default](README.md#registrierung-und-default)). Für Aktionen unter `/surfcore` bzw. `/surfcorevelocity` brauchst du zusätzlich `surf.core.admin`.

## Chat (27)

Siehe auch [Chat](../spieler/chat.md).

### Spielerbefehle

| Node | Wofür |
| --- | --- |
| `surf.core.command.msg` | `/msg` (`/dm`, `/w`, `/whisper`, `/tell`, `/pm`) |
| `surf.core.command.reply` | `/reply` (`/r`) |
| `surf.core.command.ignore` | `/ignore` |
| `surf.core.command.ignore.add` | `/ignore add <player>` |
| `surf.core.command.ignore.remove` | `/ignore remove <player>` |
| `surf.core.command.ignore.list` | `/ignore list [page]` |

### Team-Werkzeuge

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.team.teamchat` | `/teamchat` (`/tc`), `/surfcore chat teamchat` | Teamchat schreiben und empfangen |
| `surf.core.team.spy` | `/surfcore chat spy …` | private Nachrichten anderer Spieler mitlesen |
| `surf.core.team.slowchat` | `/surfcore chat slowchat …` | Slowchat ein- und ausschalten |

### Admin-Aktionen

| Node | Wofür |
| --- | --- |
| `surf.core.admin.chat.reload` | `/surfcore chat reload` |
| `surf.core.admin.chat.lookup` | `/surfcore chat lookup`, `/surfcore chat filters` |
| `surf.core.admin.chat.status` | `/surfcore chat status` |
| `surf.core.admin.chat.toggle` | `/surfcore chat toggle` |
| `surf.core.admin.chat.servers` | `/surfcore chat servers` |

### Bypässe, Sichtbarkeit und Buttons

| Node | Beschreibung |
| --- | --- |
| `surf.core.chat.bypass.filter` | Chatfilter greift nicht |
| `surf.core.chat.bypass.disabling` | darf schreiben, wenn der Chat wegen zu vieler Spieler automatisch abgeschaltet ist |
| `surf.core.chat.bypass.functionality` | darf schreiben, wenn der Chat auf diesem Server mit `/surfcore chat toggle` abgeschaltet ist |
| `surf.core.chat.bypass.spy` | kann nicht mit `/surfcore chat spy` mitgelesen werden |
| `surf.core.chat.bypass.slowchat` | Slowchat greift nicht |
| `surf.core.chat.ignore.exempt` | kann nicht ignoriert werden: `/ignore add` lehnt ab, Nachrichten, private Nachrichten und Freundschaftsanfragen kommen trotz bestehender Ignores an |
| `surf.core.chat.connection.always-show` | sieht jede Join- und Quit-Nachricht, auch mit ausgeschalteter Einstellung `connection-messages`, mit in der Config abgeschalteten Connection-Messages und (wenn er unsichtbare Spieler sehen darf) die von unsichtbaren Spielern |
| `surf.core.chat.notify.slowchat` | Meldung, wenn jemand den Slowchat umschaltet |
| `surf.core.chat.notify.functionality` | Meldung, wenn jemand den Chat auf einem Server umschaltet |
| `surf.core.chat.notify.deletion` | Meldung, wenn eine Nachricht gelöscht wird |
| `surf.core.chat.notify.moderation` | Meldungen der KI-Moderation |
| `surf.core.chat.delete` | Lösch-Button an Chatnachrichten |
| `surf.core.chat.teleport` | `[TP]`-Button an Chatnachrichten |

## Clan (24)

### Spielerbefehle

| Node | Wofür |
| --- | --- |
| `surf.core.command.clan` | `/clan` |
| `surf.core.command.clan.create` | `/clan create <name> <tag>` |
| `surf.core.command.clan.delete` | `/clan delete` |
| `surf.core.command.clan.leave` | `/clan leave` |
| `surf.core.command.clan.info` | `/clan info [clan]` |
| `surf.core.command.clan.whois` | `/clan whois <player>` |
| `surf.core.command.clan.list` | `/clan list [page]` |
| `surf.core.command.clan.members` | `/clan members [clan]` |
| `surf.core.command.clan.invite` | `/clan invite <player>` |
| `surf.core.command.clan.revoke` | `/clan revoke <player>` |
| `surf.core.command.clan.accept` | `/clan accept <clan>` |
| `surf.core.command.clan.deny` | `/clan deny <clan>` |
| `surf.core.command.clan.promote` | `/clan promote <member>` |
| `surf.core.command.clan.demote` | `/clan demote <member>` |
| `surf.core.command.clan.kick` | `/clan kick <member>` |
| `surf.core.command.clan.discord` | `/clan discord` |
| `surf.core.command.clan.color` | `/clan color` |
| `surf.core.command.clan.chat` | `/clan chat`, `/cc`, `/clanchat` |

### Perks

Welche Teile des Clan-Tags der Clan-Besitzer färben darf. Wird auch beim Join des Besitzers geprüft.

| Node | Beschreibung |
| --- | --- |
| `surf.core.clan.color.foreground` | Schriftfarbe |
| `surf.core.clan.color.background` | Hintergrundfarbe |
| `surf.core.clan.color.shadow` | Schattenfarbe |

### Admin-Aktionen

| Node | Wofür |
| --- | --- |
| `surf.core.admin.clan.reload` | `/surfcore clan reload`, `/surfcorevelocity clan reload` |
| `surf.core.admin.clan.invalidatecaches` | `/surfcore clan invalidatecaches` |
| `surf.core.admin.clan.delete` | `/surfcore clan delete <clan>` |

## Friends (11)

Siehe auch [Freunde](../spieler/freunde.md).

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.command.friend` | `/friend` | Spielerbefehl |
| `surf.core.command.friend.add` | `/friend add <player>` | |
| `surf.core.command.friend.remove` | `/friend remove` | |
| `surf.core.command.friend.list` | `/friend list [page]` | |
| `surf.core.command.friend.info` | `/friend info` | |
| `surf.core.command.friend.requests` | `/friend requests [page]` | |
| `surf.core.command.friend.accept` | `/friend accept <player>` | |
| `surf.core.command.friend.deny` | `/friend deny <player>` | |
| `surf.core.command.friend.revoke` | `/friend revoke <player>` | |
| `surf.core.admin.friends.cooldown` | `/surfcore friends cooldown …` | Cooldowns für Freundschaftsanfragen löschen |
| `surf.core.friends.cooldown.bypass` | Freundschaftsanfragen | Anfragen des Inhabers haben nie einen Cooldown |

## Playtime (5)

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.command.playtime` | `/playtime` (`/pt`) | eigene Spielzeit |
| `surf.core.playtime.others` | `/playtime <player>` | Spielzeit anderer Spieler |
| `surf.core.admin.playtime.reload` | `/surfcore playtime reload` | |
| `surf.core.admin.playtime.recalculate` | `/surfcore playtime recalculate` | |
| `surf.core.admin.playtime.pause` | `/surfcore playtime pause …` | |

## Profile (1)

| Node | Wofür |
| --- | --- |
| `surf.core.command.profile` | `/profile` |

## Settings (5)

| Node | Wofür |
| --- | --- |
| `surf.core.command.settings` | `/settings` |
| `surf.core.command.settings.toggle` | `/settings toggle` |
| `surf.core.command.settings.info` | `/settings info` |
| `surf.core.admin.settings.refresh` | `/surfcore settings refresh`, `/surfcorevelocity settings refresh` |
| `surf.core.admin.settings.list` | `/surfcore settings list`, `/surfcorevelocity settings list` |

## Connection (4)

Verknüpfung mit Discord und Twitch (Velocity).

| Node | Wofür |
| --- | --- |
| `surf.core.command.link` | `/link` |
| `surf.core.command.unlink` | `/unlink` |
| `surf.core.admin.connection.reload` | `/surfcorevelocity connection reload` |
| `surf.core.admin.connection.lookup` | `/surfcorevelocity connection lookup <player>` |

## Vanish (4)

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.team.vanish` | `/vanish`, `/vanish spectate`, `/surfcore vanish toggle\|spectate` | sich unsichtbar machen; sieht unsichtbare Spieler bis Priorität 0 |
| `surf.core.admin.vanish.reload` | `/surfcore vanish reload` | |
| `surf.core.vanish.bypass` | Sichtbarkeit | sieht alle unsichtbaren Spieler, unabhängig von ihrer Priorität |
| `surf.core.vanish.save-fly-state` | Vanish | behält den Flugmodus beim Verschwinden und Wiederauftauchen |

### Vanish-Priority

`surf.core.vanish.priority.<n>` (z. B. `surf.core.vanish.priority.10`) ist kein deklarierter Node, sondern ein Präfix mit offener Zahl. Es gilt jeweils die höchste Zahl, die ein Spieler hat:

* Ein unsichtbarer Spieler ist mit seiner Priorität versteckt (ohne Node: 0).
* Ein Betrachter sieht unsichtbare Spieler, deren Priorität höchstens so hoch ist wie seine eigene.
* Wer `surf.core.team.vanish` ohne Prioritäts-Node hat, hat Priorität 0. Wer weder Prioritäts-Node noch `surf.core.team.vanish` noch `surf.core.vanish.bypass` hat, sieht keine unsichtbaren Spieler.

Diese Regel gilt überall: im Spiel, in der Tabliste, auf den Karten, bei Freunden, in Befehlsvorschlägen und Namenssuchen.

## Queue (12)

`/surfcore queue` und `/surfcorevelocity queue`, auf allen Plattformen gleich.

| Node | Wofür |
| --- | --- |
| `surf.core.admin.queue.reload` | `… queue reload` |
| `surf.core.admin.queue.list` | `… queue list` |
| `surf.core.admin.queue.info` | `… queue info` |
| `surf.core.admin.queue.enqueue` | `… queue enqueue` |
| `surf.core.admin.queue.dequeue` | `… queue dequeue` |
| `surf.core.admin.queue.clear` | `… queue clear` |
| `surf.core.admin.queue.cleanup` | `… queue cleanup` |
| `surf.core.admin.queue.fix` | `… queue fix` |
| `surf.core.admin.queue.pause` | `… queue pause` |
| `surf.core.admin.queue.resume` | `… queue resume` |
| `surf.core.admin.queue.status` | `… queue status` |
| `surf.core.admin.queue.metrics` | `… queue metrics` |

Die Priorität in der Warteschlange ist keine Permission, sondern der LuckPerms-Meta-Wert `queue-priority` (siehe [LuckPerms](luckperms.md#queue-priority)).

## Tab, Nametag, Minimap, Content Creator (6)

| Node | Wofür |
| --- | --- |
| `surf.core.admin.tab.reload` | `/surfcore tab reload` |
| `surf.core.admin.nametag.reload` | `/surfcore nametag reload` |
| `surf.core.admin.minimap.reload` | `/surfcore minimap reload` |
| `surf.core.admin.minimap.info` | `/surfcore minimap info <player>` |
| `surf.core.admin.contentcreator.reload` | `/surfcore contentcreator reload` |
| `surf.core.admin.contentcreator.debug` | `/surfcore contentcreator debug` |

## Bitmap (2)

| Node | Wofür |
| --- | --- |
| `surf.core.admin.bitmap.translate` | `/surfcore bitmap translate` |
| `surf.core.admin.bitmap.head` | `/surfcore bitmap head` |

## Deathmessages (6)

Paper.

| Node | Wofür | Beschreibung |
| --- | --- | --- |
| `surf.core.team.death` | `/death` | Befehl überhaupt benutzen |
| `surf.core.team.death.last` | `/death last <player>` | |
| `surf.core.team.death.info` | `/death info <deathId>` | |
| `surf.core.team.death.lookup` | `/death lookup …` | |
| `surf.core.team.death.inventory` | `/death inventory <deathId>` | |
| `surf.core.deathmessages.takeitems` | – | deklariert, aber ohne Wirkung: die Inventaransicht ist nur lesbar |
