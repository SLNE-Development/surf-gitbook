---
description: >-
  Empfohlene LuckPerms-Gruppen für surf-core: was die Default-Gruppe, Premium und die Teamgruppen bekommen, mit fertigen lp-Befehlen.
icon: user-shield
---

# LuckPerms-Gruppen

surf-core vergibt keine Permission von selbst (siehe [Registrierung und Default](README.md#registrierung-und-default)). Auf Paper ist jeder Node ohne LuckPerms-Eintrag nur für Ops freigegeben, auf Velocity und Minestom für niemanden. Spieler brauchen deshalb jeden Befehl explizit über ihre Gruppe.

Die Gruppennamen auf dieser Seite sind die, die das surf-core-Repository verwendet: `default`, `premium`, `supporter`, die Event-Gruppen `community_manager`, `builder` und `jr-developer`, `developer`, `moderator` und `admin`. Wenn deine Gruppen anders heißen, ersetze die Namen.

{% hint style="info" %}
Die Befehle sind für die Konsole eines Paper- oder Minestom-Servers geschrieben (`lp …`). Auf Velocity heißt der Befehl `lpv`. Teilen sich alle Server denselben LuckPerms-Speicher, reicht es, die Befehle einmal auszuführen. Alle surf-core-Nodes werden in der Tab-Vervollständigung von `/lp … permission set` und im Web-Editor vorgeschlagen.
{% endhint %}

## Default-Gruppe

Gib der Default-Gruppe **eine explizite Liste** und **nicht** `surf.core.command.*`. Unter `surf.core.command` liegen auch Nodes, die nicht für alle Spieler gedacht sind:

* die Netzwerk-Aktionen `surf.core.command.network*`, `…lastseen`, `…nservermaxplayers`, `…info*` (Aktionen unter `/surfcore network`),
* Premium-Perks wie `/workbench`, `/anvil`, `/hat`,
* Zweige für andere Spieler wie `surf.core.command.hat.others`, `surf.core.command.echest.others`, `surf.core.command.suicide.others`.

```shell
# Chat
lp group default permission set surf.core.command.msg true
lp group default permission set surf.core.command.reply true
lp group default permission set surf.core.command.ignore true
lp group default permission set surf.core.command.ignore.add true
lp group default permission set surf.core.command.ignore.remove true
lp group default permission set surf.core.command.ignore.list true

# Freunde
lp group default permission set surf.core.command.friend true
lp group default permission set surf.core.command.friend.add true
lp group default permission set surf.core.command.friend.remove true
lp group default permission set surf.core.command.friend.list true
lp group default permission set surf.core.command.friend.info true
lp group default permission set surf.core.command.friend.requests true
lp group default permission set surf.core.command.friend.accept true
lp group default permission set surf.core.command.friend.deny true
lp group default permission set surf.core.command.friend.revoke true

# Clans
lp group default permission set surf.core.command.clan true
lp group default permission set surf.core.command.clan.create true
lp group default permission set surf.core.command.clan.delete true
lp group default permission set surf.core.command.clan.leave true
lp group default permission set surf.core.command.clan.info true
lp group default permission set surf.core.command.clan.whois true
lp group default permission set surf.core.command.clan.list true
lp group default permission set surf.core.command.clan.members true
lp group default permission set surf.core.command.clan.invite true
lp group default permission set surf.core.command.clan.revoke true
lp group default permission set surf.core.command.clan.accept true
lp group default permission set surf.core.command.clan.deny true
lp group default permission set surf.core.command.clan.promote true
lp group default permission set surf.core.command.clan.demote true
lp group default permission set surf.core.command.clan.kick true
lp group default permission set surf.core.command.clan.discord true
lp group default permission set surf.core.command.clan.color true
lp group default permission set surf.core.command.clan.chat true

# Spielzeit, Profil, Einstellungen
lp group default permission set surf.core.command.playtime true
lp group default permission set surf.core.command.profile true
lp group default permission set surf.core.command.settings true
lp group default permission set surf.core.command.settings.toggle true
lp group default permission set surf.core.command.settings.info true

# Verknüpfung, Premium (Velocity)
lp group default permission set surf.core.command.link true
lp group default permission set surf.core.command.unlink true
lp group default permission set surf.core.command.premium true

# Hub und Essentials
lp group default permission set surf.core.command.hub true
lp group default permission set surf.core.command.whereami true
lp group default permission set surf.core.command.list true
lp group default permission set surf.core.command.ping true
```

`/spawn` bekommt die Default-Gruppe nur auf einzelnen Servern. Setze dafür einen Server-Kontext:

```shell
lp group default permission set surf.core.command.spawn true server=<server>
```

{% hint style="warning" %}
Clan-Tag-Farben (`surf.core.clan.color.foreground|background|shadow`) und `surf.core.playtime.others` sind Perks und liegen bewusst nicht unter `surf.core.command`. Vergib sie den Rängen, die sie bekommen sollen.
{% endhint %}

## Premium

Die Premium-Gruppe bekommt die Perk-Befehle von Essentials:

```shell
lp group premium permission set surf.core.command.anvil true
lp group premium permission set surf.core.command.cartographytable true
lp group premium permission set surf.core.command.grindstone true
lp group premium permission set surf.core.command.loom true
lp group premium permission set surf.core.command.smithingtable true
lp group premium permission set surf.core.command.stonecutter true
lp group premium permission set surf.core.command.echest true
lp group premium permission set surf.core.command.hat true
lp group premium permission set surf.core.command.trash true
lp group premium permission set surf.core.command.rename true
lp group premium permission set surf.core.command.sign true
# /workbench nur auf Survival-Servern
lp group premium permission set surf.core.command.workbench true server=<survival-server>
```

`/premium` erkennt Premium und die Warteschlangen-Priorität an der Mitgliedschaft in zwei Gruppen. Ihre Namen stehen im Config-Store (Feature `premium`, Schlüssel `premium-group` und `priority-group`, Default `premium` und `priority`); siehe [Konfiguration](../team/konfiguration.md).

## Teamgruppen

Die folgende Verteilung ist die, die das Repository für die Essentials-Werkzeuge festlegt. Für Team- und Admin-Werkzeuge unter `/surfcore essentials …` (`god`, `speed`, `tpr`, `top`, `tpoffline`) braucht jede dieser Gruppen zusätzlich `surf.core.admin`.

| Node | `supporter` | Event-Gruppen | `developer`, `moderator` |
| --- | :---: | :---: | :---: |
| `surf.core.admin` | ✓ | ✓ | – |
| `surf.core.command.spawn` | ✓ | – | – |
| `surf.core.command.spawn.world` | ✓ | – | – |
| `surf.core.command.ping.others` | ✓ | – | – |
| `surf.core.command.back` | ✓ | ✓ | – |
| `surf.core.command.top` | ✓ | ✓ | – |
| `surf.core.team.gamemode` | ✓ | ✓ | ✓ |
| `surf.core.team.gamemode.survival` | ✓ | ✓ | – |
| `surf.core.team.gamemode.spectator` | ✓ | ✓ | – |
| `surf.core.team.gamemode.creative` | – | – | ✓ (Event-Server) |
| `surf.core.essentials.gamemode.switcher` | ✓ | ✓ | – |
| `surf.core.team.fly` | ✓ | ✓ | – |
| `surf.core.team.god` | ✓ | ✓ | – |
| `surf.core.team.speed` | ✓ | ✓ | – |
| `surf.core.team.speed.walk` | ✓ | ✓ | – |
| `surf.core.team.speed.fly` | ✓ | ✓ | – |
| `surf.core.team.teleport` | ✓ | ✓ | – |
| `surf.core.team.teleport.others` | ✓ | ✓ | – |
| `surf.core.team.teleport.offline` | ✓ | ✓ | – |
| `surf.core.team.teleportrandom` | ✓ | ✓ | – |
| `surf.core.essentials.teleportrandom.bypass` | ✓ | ✓ | – |
| `surf.core.essentials.stop.notify` | ✓ | ✓ | ✓ |
| `surf.core.essentials.restart.notify` | ✓ | ✓ | ✓ |

Die Event-Gruppen (`community_manager`, `builder`, `jr-developer`) bekommen ihre Nodes auf den Event-Servern, also mit Server-Kontext. Die Tabelle führt für `developer` und `moderator` nur die Essentials-Nodes auf, die das Repository ihnen zuordnet.

Beispiel `supporter`:

```shell
lp group supporter permission set surf.core.admin true
lp group supporter permission set surf.core.team.gamemode true
lp group supporter permission set surf.core.team.gamemode.survival true
lp group supporter permission set surf.core.team.gamemode.spectator true
lp group supporter permission set surf.core.essentials.gamemode.switcher true
lp group supporter permission set surf.core.team.fly true
lp group supporter permission set surf.core.team.teleport true
lp group supporter permission set surf.core.team.teleport.others true
lp group supporter permission set surf.core.essentials.stop.notify true
lp group supporter permission set surf.core.essentials.restart.notify true
```

Beispiel Event-Gruppe mit Server-Kontext:

```shell
lp group builder permission set surf.core.team.fly true server=<event-server>
lp group builder permission set surf.core.team.gamemode true server=<event-server>
lp group builder permission set surf.core.team.gamemode.survival true server=<event-server>
lp group builder permission set surf.core.team.gamemode.spectator true server=<event-server>
```

### Für alle Teamgruppen

Neben den Werkzeugen bekommen Teamgruppen die Ausnahmen, die Teammitglieder von normalen Spielern unterscheiden:

```shell
lp group <team-group> permission set surf.core.chat.ignore.exempt true
lp group <team-group> permission set surf.core.vanish.bypass true
lp group <team-group> permission set surf.core.friends.cooldown.bypass true
```

Die übrigen Team-Werkzeuge von surf-core (`surf.core.team.teamchat`, `…spy`, `…slowchat`, `…vanish`, `…death*`, `…premium.others`) vergibst du einzeln oder mit `surf.core.team.*`.

{% hint style="warning" %}
`surf.core.team.*` umfasst **alle** Team-Nodes, auch die, die die Tabelle oben bewusst nur einzelnen Gruppen gibt (`surf.core.team.gamemode.creative`, `surf.core.team.teleport.many`, die `.others`-Zweige). Wenn du die feine Verteilung willst, vergib die Nodes einzeln.

`surf.core.team` (ohne Suffix) ist ein eigener Node: Login über die Team-Domain auf Velocity.
{% endhint %}

Wenn du Vanish-Prioritäten nutzt, gib den Teamgruppen Prioritäts-Nodes; wer eine höhere Zahl hat, sieht mehr unsichtbare Spieler (siehe [Vanish-Priority](community.md#vanish-priority)). Die Zahlen sind frei wählbar, zum Beispiel:

```shell
lp group supporter permission set surf.core.vanish.priority.10 true
lp group moderator permission set surf.core.vanish.priority.20 true
```

## Admin

Die Admin-Gruppe bekommt `*`:

```shell
lp creategroup admin
lp group admin setweight 100
lp group admin permission set * true
```

Wer statt `*` nur surf-core freigeben will, gibt `surf.core.admin` und `surf.core.admin.*` (alle Admin-Aktionen und Vanilla-Befehle von Essentials) sowie die gewünschten Team- und Bypass-Nodes.

## Was surf-core sonst aus LuckPerms liest

### Queue-Priority

Die Priorität in der Warteschlange ist der Meta-Wert `queue-priority` (ganze Zahl, ohne Wert `0`):

```shell
lp group priority meta set queue-priority 10
```

### Tab-Reihenfolge und Präfix

* Die Tabliste sortiert nach dem höchsten LuckPerms-Gewicht (`weight`) der Gruppen eines Spielers; höhere Gewichte stehen oben.
* Der LuckPerms-Präfix wird als MiniMessage vor den Namen gesetzt.

```shell
lp group supporter setweight 20
lp group supporter meta setprefix 20 "<green>Sup </green>"
```
