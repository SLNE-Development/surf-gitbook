---
description: >-
  Alltagsbefehle wie Spawn, Back, Ping, Hut, Mülleimer, Werkbänke und das Signieren von Items.
icon: toolbox
---

# Essentials

Diese Befehle gehören zum Feature `essentials`. Die meisten gibt es auf **Paper**; welche es auch auf **Minestom** gibt, steht in der Spalte *Plattform* der [Übersicht](README.md) und in den Abschnitten unten. Ein Argument mit eigener Permission (z. B. `.others`) erscheint nur, wenn du diese Permission hast.

## Teleport und Info

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/spawn` | `[world]` | `surf.core.command.spawn` | Teleportiert dich zum Spawn deiner Welt. `[world]` braucht `surf.core.command.spawn.world`. |
| `/back` | – | `surf.core.command.back` | Teleportiert dich an den Ort vor deinem letzten Teleport. |
| `/ping` | `[target]` | `surf.core.command.ping` | Zeigt deinen Ping. `[target]` zeigt den eines anderen Spielers und braucht `surf.core.command.ping.others`. Nur Paper. |
| `/list` | `[uuids]` | `surf.core.command.list` | Listet die Spieler auf diesem Server; mit `uuids` zusätzlich ihre UUIDs. |
| `/list` | `<world>` | `surf.core.command.list.server` | Listet die Spieler einer Welt. Nur Paper. |

* Auf Minestom ist `[world]` bei `/spawn` eine Instanz; die Spawn-Punkte stehen in der Konfiguration des Features `essentials`.
* `/list` zeigt keine unsichtbaren Spieler, die du nicht sehen darfst.

## Inventar und Items

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/hat` | `[player]` | `surf.core.command.hat` | Setzt das Item in deiner Hand als Helm auf. Mit `[player]` (`surf.core.command.hat.others`) kommt dein Item auf den Kopf des anderen Spielers, sein alter Helm in deine Hand. |
| `/trash` | `[player]` | siehe unten | Öffnet einen Mülleimer (Inventar mit 54 Plätzen); was du hineinlegst, ist weg. `[player]` öffnet ihn bei einem anderen Spieler. |
| `/echest` | `[player]` | `surf.core.command.echest` | Öffnet deine Endertruhe. `[player]` (`surf.core.command.echest.others`) öffnet die eines anderen Spielers. Nur Paper. |
| `/rename` | `<content>` | `surf.core.command.rename` | Benennt das Item in deiner Hand um. |
| `/sign` | `[text]` | `surf.core.command.sign` | Signiert das Item in deiner Hand mit deinem Namen (mit LuckPerms-Präfix) und optional einem Text. |

* **`/hat`:** Ein Helm mit „Fluch der Bindung“ wird nicht getauscht, außer mit `surf.core.essentials.hat.bypass`.
* **`/rename`:** höchstens 32 Zeichen, mehr mit `surf.core.essentials.rename.bypass.length`. MiniMessage-Formatierung nur mit `surf.core.essentials.rename.minimessage`, sonst bleibt der Text, wie er ist.
* **`/sign`:** Text höchstens 50 Zeichen (mehr mit `surf.core.essentials.sign.bypass.length`), danach 30 Minuten Wartezeit (keine mit `surf.core.essentials.sign.bypass.cooldown`).

{% hint style="warning" %}
**`/trash` auf Paper:** Der Befehl setzt die Permission des Befehls zweimal; die zweite überschreibt die erste. Deshalb braucht `/trash` auf Paper `surf.core.command.trash.others`, nicht `surf.core.command.trash`. Auf Minestom gilt `surf.core.command.trash` für `/trash` und `surf.core.command.trash.others` für `[player]`.
{% endhint %}

## Werkbänke (Paper)

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/workbench` | – | `surf.core.command.workbench` | Öffnet eine Werkbank. Alias: `/wb`. |
| `/anvil` | – | `surf.core.command.anvil` | Öffnet einen Amboss. |
| `/cartographytable` | – | `surf.core.command.cartographytable` | Öffnet einen Kartografentisch. |
| `/grindstone` | – | `surf.core.command.grindstone` | Öffnet einen Schleifstein. |
| `/loom` | – | `surf.core.command.loom` | Öffnet einen Webstuhl. |
| `/smithingtable` | – | `surf.core.command.smithingtable` | Öffnet einen Schmiedetisch. |
| `/stonecutter` | – | `surf.core.command.stonecutter` | Öffnet eine Steinsäge. |

## Sonstiges

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/suicide` | `[players]` | `surf.core.command.suicide` | Tötet dich; dabei werden dein Inventar und deine Erfahrung geleert. `[players]` (`surf.core.command.suicide.others`) trifft andere Spieler. |

## Paper und Minestom im Vergleich

| Befehl | Paper | Minestom |
|---|---|---|
| `/spawn`, `/back`, `/rename`, `/sign` | ✔ | ✔ |
| `/hat`, `/trash` | `[player]` (Entity-Selektor, ein Spieler) | `[player]` (Spieler auf diesem Server) |
| `/suicide` | `[players]` (Entity-Selektor, mehrere Spieler) | `[player]` (ein Spieler) |
| `/list` | `[uuids]`, `<world>` | `[uuids]` |
| `/ping`, `/echest`, Werkbänke | ✔ | – |

Team-Befehle aus Essentials (`/gamemode`, `/teleport`, `/fly`, `/heal` …) stehen unter [Team-Befehle](team-befehle.md).
