---
description: >-
  Alle Permission-Nodes von surf-core: Namensschema, Registrierung bei LuckPerms, dynamische Nodes und die vollständige Liste pro Feature.
icon: shield-halved
---

# Berechtigungen

surf-core prüft ausschließlich Nodes unterhalb von `surf.core`. Jeder Node ist im Code genau einmal deklariert, in `CorePermissions` ([Quelltext](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/core/core-common/src/main/kotlin/dev/slne/surf/core/core/common/permission/CorePermissions.kt)), gruppiert nach Feature und auf allen Plattformen gleich.

`CorePermissions` enthält **287 Nodes** plus das Präfix `surf.core.vanish.priority` für die Vanish-Prioritäten. Dazu kommen Nodes, die erst zur Laufzeit entstehen (siehe [Dynamische Nodes](#dynamische-nodes)).

## Namensschema

| Muster | Wofür | Beispiel |
| --- | --- | --- |
| `surf.core.command.<feature>[.<sub>]` | Spielerbefehle und ihre Zweige | `surf.core.command.friend.add` |
| `surf.core.team.<name>[.<sub>]` | Team-Werkzeuge, die im Spiel benutzt werden | `surf.core.team.vanish` |
| `surf.core.admin` | den Admin-Befehl `/surfcore` bzw. `/surfcorevelocity` überhaupt sehen | – |
| `surf.core.admin.<feature>.<action>` | eine Aktion unter `/surfcore <feature> <action>` | `surf.core.admin.queue.pause` |
| `surf.core.admin.<command>[.<branch>]` | Server- und Weltverwaltung sowie die Vanilla-Befehle von Essentials | `surf.core.admin.give`, `surf.core.admin.world.create` |
| `surf.core.<feature>.<name>` | alle übrigen Prüfungen: Bypässe, Benachrichtigungen, zusätzliche Sichtbarkeit, Perks | `surf.core.chat.bypass.filter` |

Zweige eines Befehls liegen unter dessen Node (`.others`, `.many`, `.offline`, `.walk`/`.fly`, einzelne Spielmodi, Welt-Aktionen). Prüfungen, die **kein** Zweig sind (Bypässe, Benachrichtigungen, MiniMessage, F3+F4-Umschalter), liegen unter `surf.core.<feature>.…`, bei Essentials also unter `surf.core.essentials.…`.

Einige Nodes passen nicht in das Schema und sind so im Code festgelegt:

| Node | Bedeutung |
| --- | --- |
| `surf.core.team` | Login über die Team-Domain (Velocity). Ist gleichzeitig das Präfix der Team-Nodes. |
| `surf.core.bypass` | Login über eine gesperrte Domain (Velocity, Warnung statt Kick) |
| `surf.core.bypassmaxplayers` | volle Server betreten |
| `surf.core.whereamijoin` | `/whereami`-Ausgabe bei jedem Join |
| `surf.core.servernotify` | Meldungen beim Starten und Stoppen von Servern |
| `surf.core.command.lastseen`, `surf.core.command.network*`, `surf.core.command.nservermaxplayers`, `surf.core.command.info*` | Aktionen unter `/surfcore network …`, obwohl sie unter `surf.core.command` liegen |
| `surf.core.admin.maxplayers` | `/surfcore join maxplayers` (nicht `surf.core.admin.join.maxplayers`) |

{% hint style="warning" %}
Die `surf.core.command.network*`-, `…lastseen`- und `…info*`-Nodes sowie mehrere `.others`-Zweige (z. B. `surf.core.command.hat.others`) liegen unter `surf.core.command`. Wer der Default-Gruppe `surf.core.command.*` gibt, gibt ihr auch diese. Siehe [LuckPerms](luckperms.md).
{% endhint %}

## Zwei Permissions für Admin-Aktionen

`/surfcore` und `/surfcorevelocity` verlangen `surf.core.admin`. Jede Aktion darunter verlangt zusätzlich ihren eigenen Node. Ein Feature erscheint unter `/surfcore` nur, wenn du mindestens eine seiner Aktionen darfst. Das gilt auch für Team-Werkzeuge, die unter `/surfcore` liegen (z. B. `/surfcore chat spy`, `/surfcore essentials god`): Teamgruppen, die sie nutzen, brauchen `surf.core.admin`. Details: [Team & Administration](../team/README.md).

## Registrierung und Default

Alle Nodes laufen über eine Registry (`SurfPermissionRegistry`, siehe [Permission-Registry](../entwickler/permission-registry.md)). Beim Start meldet jede Plattform alle Nodes an ihr Permission-System, damit LuckPerms sie in der Tab-Vervollständigung von `/lp … permission set` und im Web-Editor vorschlägt:

| Plattform | Wie | Default |
| --- | --- | --- |
| Paper | jeder Node wird als Bukkit-`Permission` registriert | `op` (Bukkit-Standard; der Code setzt keinen anderen Default) |
| Velocity, Minestom | jeder Node wird einmal auf der LuckPerms-Gruppe `default` geprüft, das Ergebnis verworfen | kein Default: nur wer den Node über LuckPerms hat |

Kein Node in `CorePermissions` setzt einen eigenen Default. Spieler bekommen also nichts automatisch, auch keine Spielerbefehle: Du musst sie in LuckPerms vergeben.

Etwa zehn Sekunden nach dem Start schreibt Velocity bzw. Minestom ins Log, ob LuckPerms alle Nodes kennt (`LuckPerms knows all <n> surf-core permission nodes`) oder welche fehlen. Ohne geladene Gruppe `default` bleiben die Nodes dort unbekannt (Warnung im Log), funktionieren aber trotzdem.

## Dynamische Nodes

Diese Nodes stehen nicht fest in `CorePermissions`, sondern entstehen zur Laufzeit und laufen durch dieselbe Registry:

| Node | Entsteht | Wofür |
| --- | --- | --- |
| `surf.core.server.<name>` | Paper, beim Start eines Servers `<name>` | Server-Argumente von `/surfcore network server <server>`: du siehst und wählst nur Server, deren Node du hast |
| `surf.core.server.*` | wird nur geprüft, nicht deklariert | alle Server in diesen Argumenten |
| Permission einer Commandcontrol-Gruppe | Paper, beim Laden der Gruppen | sehen und ausführen der Befehle dieser Gruppe; Gruppen ohne Permission gelten für alle. Siehe [Commandcontrol](../team/commandcontrol.md) |
| `surf.core.vanish.priority.<n>` | nie deklariert (die Zahlen sind offen) | Vanish-Priorität `<n>`, siehe [Vanish-Priority](community.md#vanish-priority) |

Die Commandcontrol-Gruppen, mit denen ein neues Netzwerk startet, verwenden jeweils den Node ihres Befehls (z. B. Gruppe `friend` → `surf.core.command.friend`), damit jeder Spieler genau die surf-core-Befehle sieht, die ihm seine LuckPerms-Gruppe erlaubt. `surf.core.commandcontrol.bypass` hebt jede Filterung auf.

## Nodes pro Feature

| Seite | Features | Nodes |
| --- | --- | ---: |
| [Kern, Netzwerk und Zugang](kern.md) | Admin, Core, Hub, Network, Player, Server, Join, Maintenance, Discord-Link, Premium, Config, I18n, Commandcontrol | 57 |
| [Community-Features](community.md) | Chat, Clan, Friends, Playtime, Profile, Settings, Connection, Vanish, Queue, Tab, Nametag, Minimap, Content Creator, Bitmap, Deathmessages | 107 |
| [Essentials](essentials.md) | Spielerbefehle, Team-Werkzeuge, Administration und Vanilla-Befehle | 123 |
| **Summe** | | **287** |

Gruppen-Empfehlungen für LuckPerms: [LuckPerms-Gruppen](luckperms.md).
