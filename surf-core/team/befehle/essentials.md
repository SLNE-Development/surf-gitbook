---
description: >-
  Team- und Admin-Werkzeuge unter /surfcore essentials: Fliegen, Heilen, Spielmodus,
  Teleport, Items, Welten, Spawner und Neustart.
icon: toolbox
---

# Essentials

Die Team- und Admin-Werkzeuge der Essentials liegen unter `/surfcore essentials`. Die Permission einer Aktion hängt nicht vom Pfad ab: Sie ist dieselbe wie beim gleichnamigen Werkzeug, daher stehen hier auch `surf.core.team.*`-Nodes. Für `/surfcore` brauchst du zusätzlich immer `surf.core.admin`.

`/fly`, `/heal` und `/restart` gibt es zusätzlich als Kurzbefehl, siehe [Kurzbefehle](../shortcuts.md).

{% tabs %}
{% tab title="Paper" %}
| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore essentials fly` | `[players]` | `surf.core.team.fly` | Schaltet das Fliegen um |
| `/surfcore essentials heal` | `[players]` | `surf.core.team.heal` | Heilt Spieler und stillt ihren Hunger |
| `/surfcore essentials god` | `[players]` | `surf.core.team.god` | Macht Spieler unverwundbar oder wieder verwundbar |
| `/surfcore essentials speed` | `both\|walk\|fly [speed] [players]` | `surf.core.team.speed` | Setzt die Geh- und/oder Fluggeschwindigkeit (0–10, leer = Standard) |
| `/surfcore essentials tpr` | – | `surf.core.team.teleportrandom` | Teleportiert zu einem zufälligen Spieler |
| `/surfcore essentials top` | `[players]` | `surf.core.command.top` | Teleportiert auf den höchsten Block |
| `/surfcore essentials tpoffline` | `to <player>` \| `toplayer <player> <target>` \| `tolocation <player> <location>` | `surf.core.team.teleport.offline` | Teleportiert zu Offline-Spielern oder versetzt sie |
| `/surfcore essentials gmoffline` | `<gamemode> <player>` | `surf.core.team.gamemode.offline` | Ändert den Spielmodus eines Offline-Spielers |
| `/surfcore essentials skin` | `set <player> [target]` \| `reset [target]` | `surf.core.team.skin` | Ändert den Skin oder setzt ihn zurück |
| `/surfcore essentials hurt` | `<targets> <amount>` | `surf.core.admin.hurt` | Fügt Entitäten Schaden zu (`amount` ≥ 0) |
| `/surfcore essentials strike` | `<players>` | `surf.core.admin.strike` | Lässt Spieler vom Blitz treffen |
| `/surfcore essentials itemedit` | `displayname <name>` \| `lore <line> <text>` \| `enchant <enchantment> <level>` | `surf.core.admin.itemedit` | Bearbeitet das Item in der Hand (Level 1–255) |
| `/surfcore essentials tool` | `repair` \| `upgrade` \| `downgrade` | `surf.core.admin.tool` | Repariert, verbessert oder verschlechtert das Item in der Hand |
| `/surfcore essentials repair` | `[players]` | `surf.core.admin.repair` | Repariert das Item in der Hand |
| `/surfcore essentials fillstack` | – | `surf.core.admin.fillstack` | Füllt den Stapel in der Hand auf |
| `/surfcore essentials knight` | – | `surf.core.admin.knight` | Rüstet dich als Ritter aus |
| `/surfcore essentials makespecial` | – | `surf.core.admin.makespecial` | Markiert das Item in der Hand als Spezialitem |
| `/surfcore essentials serializeitem` | – | `surf.core.admin.serializeitem` | Serialisiert das Item in der Hand als Base64 |
| `/surfcore essentials testsound` | `<sound> [pitch] [volume]` | `surf.core.admin.testsound` | Spielt einen Sound ab, auch eigene Sounds aus dem Ressourcenpaket (Pitch 0–2, Volume ≥ 0) |
| `/surfcore essentials spawner` | `info <pos>` \| `modify delay\|count\|type\|range <pos> …` | `surf.core.admin.spawner` | Zeigt oder ändert einen Spawner |
| `/surfcore essentials world` | `list` \| `join\|delete\|unload\|lock\|unlock <world>` \| `create <name> [environment] [type] [structures] [hardcore] [seed]` \| `load <folder>` | `surf.core.admin.world` | Verwaltet die Welten dieses Servers |
| `/surfcore essentials restart schedule` | `[delay] [reason]` | `surf.core.admin.restart` | Startet den Server neu, ohne `delay` sofort |
| `/surfcore essentials restart cancel` | – | `surf.core.admin.restart` | Bricht einen geplanten Neustart ab |
{% endtab %}

{% tab title="Minestom" %}
| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore essentials fly` | `[player]` | `surf.core.team.fly` | Schaltet das Fliegen um |
| `/surfcore essentials heal` | `[player]` | `surf.core.team.heal` | Heilt Spieler und stillt ihren Hunger |
| `/surfcore essentials god` | `[player]` | `surf.core.team.god` | Macht Spieler unverwundbar oder wieder verwundbar |
| `/surfcore essentials speed` | `both <speed>` \| `walk\|fly [speed] [player]` | `surf.core.team.speed` | Setzt die Geh- und/oder Fluggeschwindigkeit (0–10, leer = Standard) |
| `/surfcore essentials tpr` | – | `surf.core.team.teleportrandom` | Teleportiert zu einem zufälligen Spieler |
| `/surfcore essentials top` | `[player]` | `surf.core.command.top` | Teleportiert auf den höchsten Block |
| `/surfcore essentials skin` | `set <name> [player]` \| `reset [player]` | `surf.core.team.skin` | Ändert den Skin oder setzt ihn zurück |
| `/surfcore essentials hurt` | `<targets> <amount>` | `surf.core.admin.hurt` | Fügt Entitäten Schaden zu |
| `/surfcore essentials strike` | `<players>` | `surf.core.admin.strike` | Lässt Spieler vom Blitz treffen |
| `/surfcore essentials itemedit` | `displayname\|lore\|enchant …` | `surf.core.admin.itemedit` | Bearbeitet das Item in der Hand |
| `/surfcore essentials tool` | `repair\|upgrade\|downgrade` | `surf.core.admin.tool` | Repariert, verbessert oder verschlechtert das Item in der Hand |
| `/surfcore essentials repair` | `[player]` | `surf.core.admin.repair` | Repariert das Item in der Hand |
| `/surfcore essentials fillstack` | – | `surf.core.admin.fillstack` | Füllt den Stapel in der Hand auf |
| `/surfcore essentials knight` | – | `surf.core.admin.knight` | Rüstet dich als Ritter aus |
| `/surfcore essentials makespecial` | – | `surf.core.admin.makespecial` | Markiert das Item in der Hand als Spezialitem |
| `/surfcore essentials testsound` | `<sound> [pitch] [volume]` | `surf.core.admin.testsound` | Spielt einen Sound ab |
| `/surfcore essentials restart` | – | `surf.core.admin.restart` | Startet den Server sofort neu |
| `/surfcore essentials restart schedule` | `<delay> [reason]` | `surf.core.admin.restart` | Startet den Server nach einer Verzögerung neu |
| `/surfcore essentials restart cancel` | – | `surf.core.admin.restart` | Bricht einen geplanten Neustart ab |
{% endtab %}
{% endtabs %}

## Zusätzliche Permissions je Unterbefehl

Einige Aktionen prüfen für Teile zusätzliche Nodes:

| Aktion | Zusätzliche Permission |
| --- | --- |
| `fly`, `heal`, `god` für andere Spieler | `surf.core.team.fly.others`, `surf.core.team.heal.others`, `surf.core.team.god.others` |
| `top`, `repair` für andere Spieler | `surf.core.command.top.others`, `surf.core.admin.repair.others` |
| `speed walk`, `speed fly` | `surf.core.team.speed.walk`, `surf.core.team.speed.fly`; für andere Spieler `….others` |
| `skin` für andere Spieler | `surf.core.team.skin.others` |
| `tpoffline toplayer`, `tpoffline tolocation` (Paper) | `surf.core.team.teleport.offline.others` |
| `itemedit displayname\|lore\|enchant` | `surf.core.admin.itemedit.name`, `….lore`, `….enchant` |
| `tool upgrade\|downgrade` | `surf.core.admin.tool.upgrade`, `surf.core.admin.tool.downgrade` |
| `world list\|join\|create\|delete\|load\|unload\|lock\|unlock` (Paper) | `surf.core.admin.world.<unterbefehl>` |

Weitere Essentials-Nodes (Benachrichtigungen, Bypässe) stehen in der [Permission-Referenz](../../berechtigungen/README.md).

## Neustart-Countdown

Die Ankündigungen eines geplanten Neustarts auf Paper steuerst du im Config-Store, Feature `essentials`, Abschnitt `restart` (Werte ab wann halbiert wird und die Countdown-Stufen in Sekunden). Wer `surf.core.essentials.restart.notify` hat, wird informiert, wenn jemand den Server sofort neu startet. Solange ein Countdown läuft, lässt die Join-Bedingung `restart` niemanden mehr auf den Server (siehe [Zugang](../zugang.md)).
