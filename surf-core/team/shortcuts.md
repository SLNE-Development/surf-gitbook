---
description: >-
  Kurze Top-Level-Befehle für Team-Werkzeuge, die auf /surfcore … zeigen, und die
  übrigen Team-Befehle mit eigenem Root.
icon: bolt
---

# Kurzbefehle

Fünf Team-Werkzeuge, die im Spiel ständig gebraucht werden, gibt es als kurzen Top-Level-Befehl. Jeder Kurzbefehl macht dasselbe wie seine Langform unter `/surfcore` und prüft dieselbe Permission. Für den Kurzbefehl brauchst du **kein** `surf.core.admin`, für die Langform schon.

## Kurzbefehle und ihre Langform

{% tabs %}
{% tab title="Paper" %}
| Befehl | Argumente | Permission | Langform |
| --- | --- | --- | --- |
| `/vanish`, `/v` | – | `surf.core.team.vanish` | `/surfcore vanish toggle` |
| `/vanish spectate` | – | `surf.core.team.vanish` | `/surfcore vanish spectate` |
| `/teamchat`, `/tc` | `<message>` | `surf.core.team.teamchat` | `/surfcore chat teamchat <message>` |
| `/fly` | `[players]` | `surf.core.team.fly` | `/surfcore essentials fly [players]` |
| `/heal` | `[players]` | `surf.core.team.heal` | `/surfcore essentials heal [players]` |
| `/restart` | `[delay] [reason]` | `surf.core.admin.restart` | `/surfcore essentials restart schedule [delay] [reason]` |
| `/restart cancel` | – | `surf.core.admin.restart` | `/surfcore essentials restart cancel` |
{% endtab %}

{% tab title="Minestom" %}
| Befehl | Argumente | Permission | Langform |
| --- | --- | --- | --- |
| `/teamchat`, `/tc` | `<message>` | `surf.core.team.teamchat` | `/surfcore chat teamchat <message>` |
| `/fly` | `[player]` | `surf.core.team.fly` | `/surfcore essentials fly [player]` |
| `/heal` | `[player]` | `surf.core.team.heal` | `/surfcore essentials heal [player]` |
| `/restart` | – | `surf.core.admin.restart` | `/surfcore essentials restart` |
| `/restart` | `<delay> [reason]` | `surf.core.admin.restart` | `/surfcore essentials restart schedule <delay> [reason]` |
| `/restart #cancel` | – | `surf.core.admin.restart` | `/surfcore essentials restart cancel` |

Vanish gibt es auf Minestom nicht.
{% endtab %}
{% endtabs %}

* `[players]` bzw. `[player]` ohne Angabe meint dich selbst. Für andere Spieler brauchst du zusätzlich `surf.core.team.fly.others` bzw. `surf.core.team.heal.others`.
* `/restart` ohne Verzögerung startet den Server sofort neu. `delay` ist eine Dauer wie `30s`, `5m` oder `1h`; sie muss mindestens eine Sekunde betragen.
* Die übrigen Team-Werkzeuge des Chats (`spy`, `slowchat`) gibt es nur unter `/surfcore chat`, siehe [Chat-Moderation](befehle/chat.md).

## Weitere Team-Befehle mit eigenem Root

Diese Befehle sind keine Kurzbefehle von `/surfcore`, sondern stehen nur auf oberster Ebene. Sie folgen im Aufbau weitgehend dem gleichnamigen Vanilla-Befehl.

| Befehl | Plattform | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/gamemode`, `/gm` | Paper, Minestom | `surf.core.team.gamemode` (+ `surf.core.team.gamemode.<modus>`, `….others`) | Ändert den Spielmodus |
| `/teleport`, `/tp` | Paper, Minestom | `surf.core.team.teleport` (+ `….others`, `….many`) | Teleportiert Spieler; auf Paper netzwerkweit |
| `/spectate` | Paper, Minestom | `surf.core.team.spectate` (+ `….others`) | Beobachtet eine Entität |
| `/clear` | Paper, Minestom | `surf.core.team.clear` (+ `….others`) | Leert ein Inventar |
| `/pinfo <player>` | Paper | `surf.core.team.info` | Zeigt Informationen über einen Spieler |
| `/death` | Paper | `surf.core.team.death` | Tode nachschlagen, siehe unten |

### `/death` (Paper)

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/death last` | `<player>` | `surf.core.team.death.last` | Zeigt den letzten Tod eines Spielers |
| `/death info` | `<deathId>` | `surf.core.team.death.info` | Zeigt die Details eines Todes |
| `/death lookup` | `[--filter value ...]` | `surf.core.team.death.lookup` | Sucht Tode nach Spieler, Zeit, Radius und Welt |
| `/death inventory` | `<deathId>` | `surf.core.team.death.inventory` | Zeigt das Inventar eines Todes |

Für jeden Unterbefehl brauchst du zusätzlich `surf.core.team.death`.

{% hint style="info" %}
Die Vanilla-Befehle, die surf-core auf Paper überschreibt (`/op`, `/whitelist`, `/stop`, `/time`, `/give` …), prüfen Nodes unter `surf.core.admin.<befehl>`. Die vollständige Liste steht in der [Permission-Referenz](../berechtigungen/README.md).
{% endhint %}
