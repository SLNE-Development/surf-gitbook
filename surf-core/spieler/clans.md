---
description: >-
  Clans gründen, Mitglieder einladen und verwalten, Clan-Tag einfärben und im Clan-Chat schreiben.
icon: shield-halved
---

# Clans

`/clan`, `/cc` und `/clanchat` gibt es auf **Paper** und **Minestom**. Clans gelten im ganzen Netzwerk.

## Befehle

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/clan` | – | `surf.core.command.clan` | Zeigt die Hilfe mit allen Unterbefehlen, die du nutzen darfst. |
| `/clan create` | `<name> <tag>` | `surf.core.command.clan.create` | Gründet einen Clan. Name 3–16 Zeichen, Tag 3–4 Zeichen. |
| `/clan info` | `[clan]` | `surf.core.command.clan.info` | Zeigt einen Clan; ohne Argument deinen eigenen. |
| `/clan whois` | `<player>` | `surf.core.command.clan.whois` | Zeigt, in welchem Clan ein Spieler ist. |
| `/clan list` | `[page]` | `surf.core.command.clan.list` | Listet alle Clans, seitenweise. |
| `/clan members` | `[clan]` | `surf.core.command.clan.members` | Zeigt die Mitglieder eines Clans; ohne Argument deines eigenen. |
| `/clan chat` | `<message>` | `surf.core.command.clan.chat` | Schreibt in den Clan-Chat. |
| `/clan invite` | `<player>` | `surf.core.command.clan.invite` | Lädt einen Spieler in deinen Clan ein. |
| `/clan revoke` | `<player>` | `surf.core.command.clan.revoke` | Zieht eine offene Einladung deines Clans zurück. |
| `/clan accept` | `<clan>` | `surf.core.command.clan.accept` | Nimmt eine Einladung an. |
| `/clan deny` | `<clan>` | `surf.core.command.clan.deny` | Lehnt eine Einladung ab. |
| `/clan promote` | `<member>` | `surf.core.command.clan.promote` | Befördert ein Mitglied. |
| `/clan demote` | `<member>` | `surf.core.command.clan.demote` | Stuft ein Mitglied herab. |
| `/clan kick` | `<member>` | `surf.core.command.clan.kick` | Wirft ein Mitglied aus dem Clan. |
| `/clan discord` | `<link>` | `surf.core.command.clan.discord` | Setzt den Discord-Einladungslink des Clans; `remove` entfernt ihn. |
| `/clan color foreground` | `<color>` | `surf.core.command.clan.color` + `surf.core.clan.color.foreground` | Färbt die Schrift des Clan-Tags. |
| `/clan color background` | `<color>` | `surf.core.command.clan.color` + `surf.core.clan.color.background` | Färbt den Hintergrund des Clan-Tags. |
| `/clan color shadow` | `<color>` | `surf.core.command.clan.color` + `surf.core.clan.color.shadow` | Färbt den Schatten des Clan-Tags. |
| `/clan leave` | – | `surf.core.command.clan.leave` | Verlässt deinen Clan, nach Bestätigung per Klick. |
| `/clan delete` | – | `surf.core.command.clan.delete` | Löst deinen Clan auf, nach Bestätigung per Klick. |
| `/cc` | `<message>` | `surf.core.command.clan.chat` | Kurzform von `/clan chat`. Alias: `/clanchat`. |

### Argumente

* `[clan]`, `<clan>`: der Clan-Tag. Bei `accept` und `deny` werden die Clans deiner offenen Einladungen vorgeschlagen; der Clan-Name funktioniert dort ebenfalls.
* `<member>`: ein Mitglied deines Clans.
* `<player>` bei `revoke`: ein Spieler mit offener Einladung deines Clans. Bei `invite` und `whois` jeder bekannte Spieler, auch offline.
* `<color>`: eine Hex-Farbe mit oder ohne `#`. Für `foreground` und `background` sechs Stellen (`#ff8800`), für `shadow` acht Stellen mit Alpha-Wert (`#ff880080`).
* `<link>` bei `discord`: ein Discord-Einladungslink. Einen Link setzen kann ein Clan erst ab 30 aktiven Mitgliedern; `remove` geht immer.

{% hint style="info" %}
Ob du einladen, befördern, rauswerfen, den Discord-Link setzen oder den Tag einfärben darfst, hängt zusätzlich von deiner Rolle im Clan ab. Fehlt dir die Rolle, bricht der Befehl mit einer Meldung ab. Die drei Farb-Permissions `surf.core.clan.color.*` sind Perks und gehören nicht zu `surf.core.command.*`.
{% endhint %}

## Klick-Aktionen

* **Einladung erhalten:** Die Nachricht hat Buttons, die `/clan accept <tag>` und `/clan deny <tag>` ausführen. Mit der Einstellung `clan:invites` aus bekommst du keine Einladungen.
* **`/clan list`:** Ein Klick auf einen Clan führt `/clan info <tag>` aus. Dafür brauchst du `surf.core.command.clan.info`.
* **`/clan leave` und `/clan delete`:** Erst der Bestätigungs-Button führt die Aktion aus. Er ist eine Minute gültig.
* **Hilfe `/clan`:** Ein Klick auf eine Zeile schreibt den Befehl in dein Chatfeld.

## Clan-Chat

`/clan chat <message>`, `/cc <message>` und `/clanchat <message>` schicken eine Nachricht an alle Mitglieder deines Clans im Netzwerk. Ohne Clan bricht der Befehl ab. Ein Klick auf eine Clan-Chat-Nachricht schlägt `/clan chat ` vor. Mit der Einstellung `clan:chat-messages` aus siehst du den Clan-Chat nicht.

## Einstellungen

| Einstellung | Standard | Wirkung |
|---|---|---|
| `clan:invites` | an | Ob du Clan-Einladungen bekommst. |
| `clan:chat-messages` | an | Ob du Nachrichten aus dem Clan-Chat siehst. |

Siehe [Einstellungen](einstellungen-profil.md#einstellungen).
