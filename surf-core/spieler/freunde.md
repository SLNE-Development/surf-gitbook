---
description: >-
  Freundschaftsanfragen senden, annehmen und deine Freundesliste verwalten.
icon: user-group
---

# Freunde

`/friend` gibt es auf **Paper** und **Minestom**. Freundschaften und Anfragen gelten im ganzen Netzwerk. Kurzformen von `/friend` gibt es nicht.

## Befehle

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/friend` | – | `surf.core.command.friend` | Zeigt die Hilfe mit allen Unterbefehlen, die du nutzen darfst. |
| `/friend add` | `<player>` | `surf.core.command.friend.add` | Schickt eine Freundschaftsanfrage. |
| `/friend list` | `[page]` | `surf.core.command.friend.list` | Zeigt deine Freunde, seitenweise. |
| `/friend info` | `<friend>` | `surf.core.command.friend.info` | Zeigt Details zu einem Freund. |
| `/friend remove` | `<friend>` | `surf.core.command.friend.remove` | Beendet eine Freundschaft, nach Bestätigung per Klick. |
| `/friend requests` | `[page]` | `surf.core.command.friend.requests` | Zeigt die Anfragen, die du erhalten hast. |
| `/friend accept` | `<player>` | `surf.core.command.friend.accept` | Nimmt eine erhaltene Anfrage an. |
| `/friend deny` | `<player>` | `surf.core.command.friend.deny` | Lehnt eine erhaltene Anfrage ab. |
| `/friend revoke` | `<player>` | `surf.core.command.friend.revoke` | Zieht eine Anfrage zurück, die du gesendet hast. |

Die Argumente schlagen nur passende Spieler vor: `<friend>` deine Freunde, `<player>` bei `accept`/`deny` die Absender deiner offenen Anfragen, bei `revoke` die Empfänger deiner gesendeten Anfragen. `/friend add` nimmt jeden bekannten Spieler an, auch wenn er offline ist.

## Klick-Aktionen

* **Anfrage erhalten:** Die Nachricht hat einen ✔- und einen ❌-Button, die `/friend accept <player>` bzw. `/friend deny <player>` ausführen. Mit der Einstellung `friend:sounds` hörst du dazu einen Ton.
* **Anfrage gesendet:** Die Bestätigung hat einen Button, der `/friend revoke <player>` ausführt.
* **Anfrage schon erhalten:** Schickst du jemandem eine Anfrage, der dir bereits eine geschickt hat, bekommst du einen Button für `/friend accept <player>`.
* **`/friend requests`:** Ein Klick auf einen Eintrag führt `/friend accept <player>` aus.
* **`/friend remove`:** Die Freundschaft endet erst, wenn du den Bestätigungs-Button anklickst. Der Button ist eine Minute gültig.
* **Beim Betreten des Netzwerks:** Sind Freunde online oder hast du offene Anfragen, bekommst du je eine Nachricht mit einem Button, der `/friend list` bzw. `/friend requests` ausführt. Gezählt werden Freunde im ganzen Netzwerk, ohne unsichtbare Freunde, die du nicht sehen darfst.

## Wann eine Anfrage nicht ankommt

* Der Empfänger hat die Einstellung `friend:requests` ausgeschaltet oder ignoriert dich (siehe [Chat](chat.md#ignore-liste)).
* Für denselben Spieler läuft noch eine Wartezeit; die Meldung nennt die Restzeit. Spieler mit `surf.core.friends.cooldown.bypass` haben keine Wartezeit.
* Es gibt schon eine Freundschaft oder eine offene Anfrage.

## Einstellungen

| Einstellung | Standard | Wirkung |
|---|---|---|
| `friend:requests` | an | Ob du überhaupt Freundschaftsanfragen bekommst. |
| `friend:request-notifications` | an | Die Nachricht mit den ✔/❌-Buttons, wenn du eine Anfrage bekommst. |
| `friend:notifications` | an | Meldungen, wenn ein Freund auf deinem Server online oder offline geht. |
| `friend:sounds` | an | Töne zu Anfragen und zu diesen Meldungen. |

Umschalten mit `/settings toggle <setting> [on|off]` oder im Menü `/settings`, siehe [Einstellungen](einstellungen-profil.md#einstellungen).

{% hint style="info" %}
Das Profil-Menü (`/profile`) hat zusätzlich eine Freundesansicht, siehe [Profil](einstellungen-profil.md#profil).
{% endhint %}
