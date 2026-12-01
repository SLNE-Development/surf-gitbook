---
description: >-
  Permission-Nodes von Essentials: Spielerbefehle, Team-Werkzeuge, Server- und Weltverwaltung sowie die Vanilla-Befehle.
icon: toolbox
---

# Essentials

123 Nodes. Default überall: Paper `op`, Minestom keiner (siehe [Registrierung und Default](README.md#registrierung-und-default)). Alle Nodes gelten auf Paper; die Spalte **M** zeigt, ob Minestom den Node ebenfalls prüft.

Aufteilung im Code:

* Spielerbefehle: `surf.core.command.<command>[.<branch>]`
* Team-Werkzeuge: `surf.core.team.<command>[.<branch>]`
* Verwaltung, Vanilla-Befehle, Cheat- und Debug-Werkzeuge: `surf.core.admin.<command>[.<branch>]`
* Alle übrigen Prüfungen (Bypässe, Benachrichtigungen, MiniMessage, Spielmodus-Umschalter): `surf.core.essentials.<command>.<name>`

{% hint style="info" %}
Viele Team- und Admin-Werkzeuge sind Aktionen von `/surfcore essentials <action>` (z. B. `god`, `speed`, `tpr`, `top`, `tpoffline`, `gmoffline`, `skin`, `hurt`, `strike`, `itemedit`, `tool`, `spawner`, `world`, `serializeitem`, `testsound`, `repair`, `fillstack`, `knight`, `makespecial`). Dafür brauchst du zusätzlich `surf.core.admin`. `/fly`, `/heal` und `/restart` gibt es außerdem als eigene Befehle.
{% endhint %}

## Spielerbefehle (31)

| Node | Wofür | Beschreibung | M |
| --- | --- | --- | :---: |
| `surf.core.command.spawn` | `/spawn` | | ✓ |
| `surf.core.command.spawn.world` | `/spawn <world>` | Spawn einer bestimmten Welt | ✓ |
| `surf.core.command.ping` | `/ping` | | – |
| `surf.core.command.ping.others` | `/ping <player>` | Ping anderer Spieler | – |
| `surf.core.command.back` | `/back` | | ✓ |
| `surf.core.command.top` | `/surfcore essentials top` | auf den höchsten Block teleportieren | ✓ |
| `surf.core.command.top.others` | `/surfcore essentials top <player>` | andere Spieler | ✓ |
| `surf.core.command.anvil` | `/anvil` | | – |
| `surf.core.command.cartographytable` | `/cartographytable` | | – |
| `surf.core.command.grindstone` | `/grindstone` | | – |
| `surf.core.command.loom` | `/loom` | | – |
| `surf.core.command.smithingtable` | `/smithingtable` | | – |
| `surf.core.command.stonecutter` | `/stonecutter` | | – |
| `surf.core.command.workbench` | `/workbench` (`/wb`) | | – |
| `surf.core.command.echest` | `/echest` | eigene Endertruhe | – |
| `surf.core.command.echest.others` | `/echest <player>` | Endertruhe anderer Spieler | – |
| `surf.core.command.hat` | `/hat` | | ✓ |
| `surf.core.command.hat.others` | `/hat <player>` | andere Spieler | ✓ |
| `surf.core.essentials.hat.bypass` | `/hat` | ignoriert die Sperre „Rüstung gesperrt“ | ✓ |
| `surf.core.command.trash` | `/trash` | | ✓ |
| `surf.core.command.trash.others` | `/trash <player>` | andere Spieler | ✓ |
| `surf.core.command.rename` | `/rename` | | ✓ |
| `surf.core.essentials.rename.bypass.length` | `/rename` | Längenbegrenzung greift nicht | ✓ |
| `surf.core.essentials.rename.minimessage` | `/rename` | MiniMessage im Namen | ✓ |
| `surf.core.command.sign` | `/sign` | | ✓ |
| `surf.core.essentials.sign.bypass.cooldown` | `/sign` | Cooldown greift nicht | ✓ |
| `surf.core.essentials.sign.bypass.length` | `/sign` | Längenbegrenzung greift nicht | ✓ |
| `surf.core.command.suicide` | `/suicide` | | ✓ |
| `surf.core.command.suicide.others` | `/suicide <player>` | andere Spieler | ✓ |
| `surf.core.command.list` | `/list` | | ✓ |
| `surf.core.command.list.server` | `/list <world>` | Spieler einer Welt | – |

## Team-Werkzeuge (33)

| Node | Wofür | Beschreibung | M |
| --- | --- | --- | :---: |
| `surf.core.team.gamemode` | `/gamemode` (`/gm`) | | ✓ |
| `surf.core.team.gamemode.others` | `/gamemode <mode> <player>` | andere Spieler | ✓ |
| `surf.core.team.gamemode.offline` | `/surfcore essentials gmoffline` | Spielmodus von Offline-Spielern | – |
| `surf.core.team.gamemode.survival` | `/gamemode`, F3+F4 | Spielmodus Survival | ✓ |
| `surf.core.team.gamemode.creative` | `/gamemode`, F3+F4 | Spielmodus Creative | ✓ |
| `surf.core.team.gamemode.adventure` | `/gamemode`, F3+F4 | Spielmodus Adventure | ✓ |
| `surf.core.team.gamemode.spectator` | `/gamemode`, F3+F4 | Spielmodus Spectator | ✓ |
| `surf.core.essentials.gamemode.switcher` | F3+F4 | Spielmodus-Umschalter benutzen (zusätzlich gilt der Node des Ziel-Spielmodus) | ✓ |
| `surf.core.team.fly` | `/fly`, `/surfcore essentials fly` | | ✓ |
| `surf.core.team.fly.others` | `/fly <players>` | andere Spieler | ✓ |
| `surf.core.team.god` | `/surfcore essentials god` | | ✓ |
| `surf.core.team.god.others` | `/surfcore essentials god <player>` | andere Spieler | ✓ |
| `surf.core.team.heal` | `/heal`, `/surfcore essentials heal` | | ✓ |
| `surf.core.team.heal.others` | `/heal <player>` | andere Spieler | ✓ |
| `surf.core.team.speed` | `/surfcore essentials speed` | | ✓ |
| `surf.core.team.speed.walk` | `/surfcore essentials speed walk` | Laufgeschwindigkeit | ✓ |
| `surf.core.team.speed.walk.others` | `… speed walk … <player>` | andere Spieler | ✓ |
| `surf.core.team.speed.fly` | `/surfcore essentials speed fly` | Fluggeschwindigkeit | ✓ |
| `surf.core.team.speed.fly.others` | `… speed fly … <player>` | andere Spieler | ✓ |
| `surf.core.team.teleport` | `/teleport` (`/tp`) | | ✓ |
| `surf.core.team.teleport.others` | `/teleport` | andere Spieler teleportieren | ✓ |
| `surf.core.team.teleport.many` | `/teleport` | mehrere Spieler auf einmal | ✓ |
| `surf.core.team.teleport.offline` | `/surfcore essentials tpoffline` | zur Position eines Offline-Spielers | – |
| `surf.core.team.teleport.offline.others` | `/surfcore essentials tpoffline` | Offline-Spieler versetzen | – |
| `surf.core.team.teleportrandom` | `/surfcore essentials tpr` | zu einem zufälligen Spieler | ✓ |
| `surf.core.essentials.teleportrandom.bypass` | `/surfcore essentials tpr` | wird nie als Ziel gewählt | ✓ |
| `surf.core.team.spectate` | `/spectate` | | ✓ |
| `surf.core.team.spectate.others` | `/spectate` | für andere Spieler | ✓ |
| `surf.core.team.info` | `/pinfo` | Spielerinfo | – |
| `surf.core.team.clear` | `/clear` | | ✓ |
| `surf.core.team.clear.others` | `/clear <player>` | andere Spieler | ✓ |
| `surf.core.team.skin` | `/surfcore essentials skin` | | ✓ |
| `surf.core.team.skin.others` | `/surfcore essentials skin … <player>` | andere Spieler | ✓ |

## Verwaltung, Vanilla-Befehle, Cheat- und Debug-Werkzeuge (59)

| Node | Wofür | Beschreibung | M |
| --- | --- | --- | :---: |
| `surf.core.admin.broadcast` | `/broadcast chat\|actionbar\|title …` | | – |
| `surf.core.admin.stop` | `/stop` | | ✓ |
| `surf.core.essentials.stop.notify` | `/stop` | Meldung beim Stoppen | ✓ |
| `surf.core.admin.restart` | `/restart`, `/surfcore essentials restart` | | ✓ |
| `surf.core.essentials.restart.notify` | `/restart` | Meldung beim Neustart | ✓ |
| `surf.core.admin.reload` | `/reload` | | – |
| `surf.core.admin.op` | `/op` | | – |
| `surf.core.admin.deop` | `/deop` | | – |
| `surf.core.admin.whitelist` | `/whitelist` | | – |
| `surf.core.admin.defaultgamemode` | `/defaultgamemode` | | – |
| `surf.core.admin.difficulty` | `/difficulty` | | – |
| `surf.core.admin.gamerule` | `/gamerule` | | – |
| `surf.core.admin.function` | `/function` | | – |
| `surf.core.admin.advancement` | `/advancement` | | – |
| `surf.core.admin.attribute` | `/attribute` | | ✓ |
| `surf.core.admin.execute.asserver` | `/execute as_server …` | Rest des Befehls als Konsole ausführen | – |
| `surf.core.admin.seed` | `/seed` | | – |
| `surf.core.admin.setworldspawn` | `/setworldspawn` | | – |
| `surf.core.admin.setidletimeout` | `/setidletimeout` | | – |
| `surf.core.admin.time` | `/time` | | ✓ |
| `surf.core.admin.weather` | `/weather` | | ✓ |
| `surf.core.admin.give` | `/give` | | ✓ |
| `surf.core.admin.enchantment` | `/enchantment` (`/enchant`) | | ✓ |
| `surf.core.admin.experience` | `/experience` (`/xp`) | | ✓ |
| `surf.core.admin.effect` | `/effect` | | ✓ |
| `surf.core.admin.kill` | `/kill` | | ✓ |
| `surf.core.admin.kill.others` | `/kill <targets>` | andere Ziele | ✓ |
| `surf.core.admin.kill.many` | `/kill <targets>` | mehrere Ziele | ✓ |
| `surf.core.admin.kill.hashtag` | `/kill` | Ziele nach Entity-Type-Tag | ✓ |
| `surf.core.admin.hurt` | `/damage`, `/surfcore essentials hurt` | | ✓ |
| `surf.core.admin.strike` | `/surfcore essentials strike` | Blitz | ✓ |
| `surf.core.admin.summon` | `/summon` | | ✓ |
| `surf.core.admin.ride` | `/ride` | | ✓ |
| `surf.core.admin.sound` | `/sound` | | ✓ |
| `surf.core.admin.testsound` | `/surfcore essentials testsound` | | ✓ |
| `surf.core.admin.repair` | `/surfcore essentials repair` | | ✓ |
| `surf.core.admin.repair.others` | `/surfcore essentials repair <player>` | andere Spieler | ✓ |
| `surf.core.admin.fillstack` | `/surfcore essentials fillstack` | | ✓ |
| `surf.core.admin.itemedit` | `/surfcore essentials itemedit` | | ✓ |
| `surf.core.admin.itemedit.name` | `… itemedit` | Namen ändern | ✓ |
| `surf.core.admin.itemedit.lore` | `… itemedit` | Lore ändern | ✓ |
| `surf.core.admin.itemedit.enchant` | `… itemedit` | Verzauberungen ändern | ✓ |
| `surf.core.admin.tool` | `/surfcore essentials tool` | | ✓ |
| `surf.core.admin.tool.upgrade` | `… tool upgrade` | | ✓ |
| `surf.core.admin.tool.downgrade` | `… tool downgrade` | | ✓ |
| `surf.core.admin.makespecial` | `/surfcore essentials makespecial` | auf Paper nicht auf Survival-Servern registriert | ✓ |
| `surf.core.admin.knight` | `/surfcore essentials knight` | | ✓ |
| `surf.core.admin.spawner` | `/surfcore essentials spawner` | | – |
| `surf.core.admin.serializeitem` | `/surfcore essentials serializeitem` | | – |
| `surf.core.admin.world` | `/surfcore essentials world` | | – |
| `surf.core.admin.world.list` | `… world list` | | – |
| `surf.core.admin.world.join` | `… world join` | | – |
| `surf.core.admin.world.create` | `… world create` | | – |
| `surf.core.admin.world.delete` | `… world delete` | | – |
| `surf.core.admin.world.load` | `… world load` | | – |
| `surf.core.admin.world.unload` | `… world unload` | | – |
| `surf.core.admin.world.lock` | `… world lock` | | – |
| `surf.core.admin.world.unlock` | `… world unlock` | | – |
| `surf.core.essentials.world.bypass` | Welten | betritt gesperrte Welten | – |
