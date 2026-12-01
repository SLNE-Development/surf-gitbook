---
description: >-
  Eigenständige Befehle für Team und Administration: Team-Chat, Vanish, Todes-Lookup, Gamemode,
  Teleport und die überschriebenen Vanilla-Befehle.
icon: user-shield
---

# Team-Befehle

Diese Befehle sind eigenständige Befehle (nicht unter `/surfcore`), brauchen aber eine Team- (`surf.core.team.*`) oder Admin-Permission (`surf.core.admin.*`). Normale Spieler sehen sie nicht. Die Verwaltung über `/surfcore` und `/surfcorevelocity` steht unter [Team und Administration](../team/README.md), alle Permissions in der [Permission-Referenz](../berechtigungen/README.md).

## Chat und Vanish

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/teamchat` | `<message>` | `surf.core.team.teamchat` | Nachricht an alle Team-Mitglieder im Netzwerk. Alias: `/tc`. Paper und Minestom. |
| `/vanish` | – | `surf.core.team.vanish` | Schaltet Vanish an oder aus. Alias: `/v`. Nur Paper. |
| `/vanish spectate` | – | `surf.core.team.vanish` | Schaltet den Spectate-Modus an oder aus. Nur Paper. |

* Mit `surf.core.team.teamchat` empfängst du auch den Team-Chat. Ein Klick auf eine Team-Chat-Nachricht schlägt `/teamchat ` vor.
* Wer dich im Vanish sieht, hängt von `surf.core.vanish.priority.<n>` und `surf.core.vanish.bypass` ab.
* `/teamchat` und `/vanish` sind Kurzformen von `/surfcore chat teamchat` bzw. `/surfcore vanish toggle|spectate`.

## Tode nachschlagen (Paper)

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/death` | – | `surf.core.team.death` | Zeigt die Hilfe. Ohne diese Permission gibt es keinen der Unterbefehle. |
| `/death last` | `<player>` | `surf.core.team.death.last` | Zeigt den letzten Tod eines Spielers. |
| `/death info` | `<deathId>` | `surf.core.team.death.info` | Zeigt einen Tod anhand seiner ID (UUID). |
| `/death lookup` | `[--player <name>] [--time <dauer>] [--radius <blöcke>] [--world <welt>] [--limit <n>] [--page <n>]` | `surf.core.team.death.lookup` | Sucht Tode mit Filtern. |
| `/death inventory` | `<deathId>` | `surf.core.team.death.inventory` | Zeigt das Inventar zum Zeitpunkt des Todes (nur ansehen). |

* `--time` ist eine Zeitspanne zurück ab jetzt: Zahl plus `s`, `m`, `h`, `d` oder `w`, z. B. `2h`.
* `--radius` sucht um deine Position; ohne `--world` in deiner aktuellen Welt.
* `--limit` ist standardmäßig 50.
* Die Detailansicht hat Buttons: **Teleport** führt `/tp <x> <y> <z> <welt>` aus, **Inventar** führt `/death inventory <deathId>` aus. Ein Klick auf einen Wert kopiert ihn.

## Gamemode, Teleport und Co.

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/gamemode` | `<gamemode> [target]` | `surf.core.team.gamemode` | Setzt den Spielmodus. Alias: `/gm`. `[target]` braucht `surf.core.team.gamemode.others`. |
| `/teleport` | siehe unten | `surf.core.team.teleport` | Teleportiert dich oder andere. Alias: `/tp`. |
| `/spectate` | `[target] [player]` | `surf.core.team.spectate` | Beobachtet ein Entity im Spectator-Modus. `[player]` braucht `surf.core.team.spectate.others`. |
| `/clear` | `[targets] [item] [maxCount]` | `surf.core.team.clear` | Leert Inventare wie Vanilla. `[targets]` braucht `surf.core.team.clear.others`. |
| `/fly` | Paper: `[players]`, Minestom: `[player]` | `surf.core.team.fly` | Schaltet Fliegen an oder aus. Andere Spieler brauchen `surf.core.team.fly.others`. |
| `/heal` | Paper: `[players]`, Minestom: `[player]` | `surf.core.team.heal` | Heilt und sättigt. Andere Spieler brauchen `surf.core.team.heal.others`. |
| `/pinfo` | `<player>` | `surf.core.team.info` | Zeigt Details zu einem Spieler (UUID, Adresse, Client, Gesundheit, Ping, Position). Nur Paper. |

* **`<gamemode>`** nimmt `survival`/`s`/`0`, `creative`/`c`/`1`, `adventure`/`a`/`2` und `spectator`/`sp`/`3`. Für jeden Modus brauchst du zusätzlich `surf.core.team.gamemode.<modus>`. Dieselben Modus-Permissions gelten auf Paper für den Gamemode-Umschalter (F3+F4); mit `surf.core.essentials.gamemode.switcher` wird er beim Join freigeschaltet.
* **`/teleport`** folgt dem Vanilla-Befehl: `<location>`, `<destination>`, `<targets> <destination>` und `<targets> <location> [rotation | facing …]`. `<targets>` braucht `surf.core.team.teleport.others`, viele Entities auf einmal `surf.core.team.teleport.many`. Nur auf Paper: `<location> <world>`, und ist `<destination>` ein Spielername, der auf diesem Server nicht online ist, bringt dich der Befehl zu diesem Spieler auf seinen Server im Netzwerk.
* **`/pinfo`** hat Buttons zu laby.net und NameMC sowie einen Button, der `/tp <name>` ausführt.
* `/fly` und `/heal` sind Kurzformen von `/surfcore essentials fly|heal`.

## Neustart und Stopp

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/restart` | `[delay] [reason]` | `surf.core.admin.restart` | Ohne Argument sofortiger Neustart, sonst nach `delay` mit Countdown-Ankündigung. |
| `/restart cancel` | – | `surf.core.admin.restart` | Bricht einen geplanten Neustart ab. Auf Minestom heißt der Unterbefehl `/restart #cancel`. |
| `/stop` | – | `surf.core.admin.stop` | Stoppt den Server und kickt alle Spieler mit einer Nachricht in ihrer Sprache. Paper und Minestom. |

Spieler mit `surf.core.essentials.restart.notify` bzw. `surf.core.essentials.stop.notify` werden benachrichtigt. `/restart` ist die Kurzform von `/surfcore essentials restart`.

## Überschriebene Vanilla-Befehle

Diese Befehle überschreiben die Vanilla-Befehle gleichen Namens und verhalten sich weitgehend wie Vanilla. Sie brauchen jeweils eine Admin-Permission.

| Befehl | Permission | Plattform | Besonderheit |
|---|---|---|---|
| `/give` | `surf.core.admin.give` | Paper, Minestom | |
| `/kill` | `surf.core.admin.kill` | Paper, Minestom | Andere: `.others`, viele: `.many`, `#<entity type\|tag>`: `.hashtag`. |
| `/effect` | `surf.core.admin.effect` | Paper, Minestom | `give`, `clear`, `list`. |
| `/enchantment` | `surf.core.admin.enchantment` | Paper, Minestom | Alias: `/enchant`. |
| `/experience` | `surf.core.admin.experience` | Paper, Minestom | Alias: `/xp`. |
| `/time` | `surf.core.admin.time` | Paper, Minestom | |
| `/weather` | `surf.core.admin.weather` | Paper, Minestom | |
| `/summon` | `surf.core.admin.summon` | Paper, Minestom | Zusätzlich `<amount>`. |
| `/ride` | `surf.core.admin.ride` | Paper, Minestom | |
| `/attribute` | `surf.core.admin.attribute` | Paper, Minestom | |
| `/damage` | `surf.core.admin.hurt` | Paper, Minestom | |
| `/sound` | `surf.core.admin.sound` | Paper, Minestom | `sound play …` (wie `playsound`) und `sound stop …` (wie `stopsound`). |
| `/advancement` | `surf.core.admin.advancement` | Paper | |
| `/defaultgamemode` | `surf.core.admin.defaultgamemode` | Paper | |
| `/difficulty` | `surf.core.admin.difficulty` | Paper | Zusätzlich `[world]`. |
| `/function` | `surf.core.admin.function` | Paper | |
| `/gamerule` | `surf.core.admin.gamerule` | Paper | |
| `/op`, `/deop` | `surf.core.admin.op`, `surf.core.admin.deop` | Paper | |
| `/reload` | `surf.core.admin.reload` | Paper | |
| `/seed` | `surf.core.admin.seed` | Paper | Zusätzlich `[world]`. |
| `/setidletimeout` | `surf.core.admin.setidletimeout` | Paper | |
| `/setworldspawn` | `surf.core.admin.setworldspawn` | Paper | Zusätzlich `<pos> <world>`. |
| `/whitelist` | `surf.core.admin.whitelist` | Paper | |
| `/execute as_server …` | `surf.core.admin.execute.asserver` | Paper | Zusatz zu Vanilla-`/execute`: führt den Rest als Konsole aus. |
| `/broadcast` | `surf.core.admin.broadcast` | Paper | `chat <message>`, `actionbar <message>`, `title <title> <subtitle>` (MiniMessage) an alle Spieler dieses Servers. |
