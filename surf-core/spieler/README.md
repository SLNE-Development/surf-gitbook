---
description: >-
  Übersicht aller eigenständigen Befehle von surf-core mit Plattform, Permission und Link zur Detailseite.
icon: terminal
---

# Spielerbefehle

Hier stehen alle Befehle, die surf-core als eigenen Befehl registriert, also alles außer `/surfcore` und `/surfcorevelocity`. Die Unterbefehle dieser beiden findest du unter [Team und Administration](../team/README.md).

{% hint style="info" %}
* **Plattform:** Paper- und Minestom-Befehle laufen auf dem Server, Velocity-Befehle auf dem Proxy.
* **Feature-Switches:** Ein Befehl ist nur da, wenn sein Feature auf dem Server aktiv ist, siehe [Features](../ueberblick/features.md).
* **Permissions:** Spielerbefehle liegen unter `surf.core.command.*`. Hast du die Permission eines Befehls oder Unterbefehls nicht, wird er dir weder angezeigt noch vorgeschlagen. Alle Nodes stehen in der [Permission-Referenz](../berechtigungen/README.md), Gruppen-Empfehlungen unter [LuckPerms](../berechtigungen/luckperms.md).
* **Unsichtbare Spieler:** Spieler im Vanish werden in Spieler-Argumenten nicht vorgeschlagen und verhalten sich wie Spieler, die offline sind, außer du darfst sie sehen.
* **Hilfe:** `/friend`, `/clan`, `/ignore`, `/death` und `/settings help` zeigen eine Hilfe mit allen Unterbefehlen, die du nutzen darfst. Ein Klick auf eine Zeile schreibt den Befehl in dein Chatfeld.
{% endhint %}

## Spielerbefehle

| Befehl | Aliase | Plattform | Permission | Seite |
|---|---|---|---|---|
| `/msg <player> <message>` | `/dm`, `/w`, `/whisper`, `/tell`, `/pm` | Paper, Minestom | `surf.core.command.msg` | [Chat](chat.md) |
| `/reply <message>` | `/r` | Paper, Minestom | `surf.core.command.reply` | [Chat](chat.md) |
| `/ignore add\|remove\|list` | – | Paper, Minestom | `surf.core.command.ignore[.add\|.remove\|.list]` | [Chat](chat.md#ignore-liste) |
| `/friend …` | – | Paper, Minestom | `surf.core.command.friend[.<sub>]` | [Freunde](freunde.md) |
| `/clan …` | – | Paper, Minestom | `surf.core.command.clan[.<sub>]` | [Clans](clans.md) |
| `/cc <message>` | `/clanchat` | Paper, Minestom | `surf.core.command.clan.chat` | [Clans](clans.md#clan-chat) |
| `/settings [help\|toggle\|info]` | – | Paper, Minestom | `surf.core.command.settings[.toggle\|.info]` | [Einstellungen](einstellungen-profil.md#einstellungen) |
| `/profile` | – | Paper, Minestom | `surf.core.command.profile` | [Profil](einstellungen-profil.md#profil) |
| `/playtime [player]` | `/pt` | Paper, Minestom | `surf.core.command.playtime` | [Spielzeit](einstellungen-profil.md#spielzeit) |
| `/hub` | `/lobby`, `/l` | Paper, Minestom | `surf.core.command.hub` | [Netzwerk](netzwerk.md) |
| `/whereami` | – | Paper, Minestom | `surf.core.command.whereami` | [Netzwerk](netzwerk.md) |
| `/link [code]` | – | Velocity | `surf.core.command.link` | [Netzwerk](netzwerk.md) |
| `/unlink` | – | Velocity | `surf.core.command.unlink` | [Netzwerk](netzwerk.md) |
| `/premium [player]` | – | Velocity | `surf.core.command.premium` | [Netzwerk](netzwerk.md#premium-velocity) |
| `/spawn [world]` | – | Paper, Minestom | `surf.core.command.spawn` | [Essentials](essentials.md) |
| `/back` | – | Paper, Minestom | `surf.core.command.back` | [Essentials](essentials.md) |
| `/ping [target]` | – | Paper | `surf.core.command.ping` | [Essentials](essentials.md) |
| `/list [uuids\|<world>]` | – | Paper, Minestom | `surf.core.command.list` | [Essentials](essentials.md) |
| `/hat [player]` | – | Paper, Minestom | `surf.core.command.hat` | [Essentials](essentials.md#inventar-und-items) |
| `/trash [player]` | – | Paper, Minestom | `surf.core.command.trash` (Paper: siehe Seite) | [Essentials](essentials.md#inventar-und-items) |
| `/echest [player]` | – | Paper | `surf.core.command.echest` | [Essentials](essentials.md#inventar-und-items) |
| `/rename <content>` | – | Paper, Minestom | `surf.core.command.rename` | [Essentials](essentials.md#inventar-und-items) |
| `/sign [text]` | – | Paper, Minestom | `surf.core.command.sign` | [Essentials](essentials.md#inventar-und-items) |
| `/suicide [players]` | – | Paper, Minestom | `surf.core.command.suicide` | [Essentials](essentials.md#sonstiges) |
| `/workbench` | `/wb` | Paper | `surf.core.command.workbench` | [Essentials](essentials.md) |
| `/anvil`, `/cartographytable`, `/grindstone`, `/loom`, `/smithingtable`, `/stonecutter` | – | Paper | `surf.core.command.<name>` | [Essentials](essentials.md) |

## Team- und Admin-Befehle mit eigenem Namen

Diese Befehle sind eigenständig, aber nur für das Team oder die Administration gedacht. Details unter [Team-Befehle](team-befehle.md).

| Befehl | Aliase | Plattform | Permission | Seite |
|---|---|---|---|---|
| `/teamchat <message>` | `/tc` | Paper, Minestom | `surf.core.team.teamchat` | [Team-Befehle](team-befehle.md#chat-und-vanish) |
| `/vanish [spectate]` | `/v` | Paper | `surf.core.team.vanish` | [Team-Befehle](team-befehle.md#chat-und-vanish) |
| `/death last\|info\|lookup\|inventory` | – | Paper | `surf.core.team.death[.<sub>]` | [Team-Befehle](team-befehle.md#tode-nachschlagen-paper) |
| `/gamemode <gamemode> [target]` | `/gm` | Paper, Minestom | `surf.core.team.gamemode` | [Team-Befehle](team-befehle.md#gamemode-teleport-und-co) |
| `/teleport …` | `/tp` | Paper, Minestom | `surf.core.team.teleport` | [Team-Befehle](team-befehle.md#gamemode-teleport-und-co) |
| `/spectate [target] [player]` | – | Paper, Minestom | `surf.core.team.spectate` | [Team-Befehle](team-befehle.md#gamemode-teleport-und-co) |
| `/clear …` | – | Paper, Minestom | `surf.core.team.clear` | [Team-Befehle](team-befehle.md#gamemode-teleport-und-co) |
| `/fly`, `/heal` | – | Paper, Minestom | `surf.core.team.fly`, `surf.core.team.heal` | [Team-Befehle](team-befehle.md#gamemode-teleport-und-co) |
| `/pinfo <player>` | – | Paper | `surf.core.team.info` | [Team-Befehle](team-befehle.md#gamemode-teleport-und-co) |
| `/restart`, `/stop` | – | Paper, Minestom | `surf.core.admin.restart`, `surf.core.admin.stop` | [Team-Befehle](team-befehle.md#neustart-und-stopp) |
| `/premium <player>` | – | Velocity | `surf.core.team.premium.others` | [Netzwerk](netzwerk.md#premium-velocity) |
| Vanilla-Befehle (`/give`, `/kill`, `/time`, `/whitelist` …) und `/broadcast` | – | Paper, teils Minestom | `surf.core.admin.<befehl>` | [Team-Befehle](team-befehle.md) |
