---
description: >-
  Private Nachrichten, Antworten und die Ignore-Liste.
icon: comments
---

# Chat

Die Chat-Befehle gibt es auf **Paper** und **Minestom**. Private Nachrichten funktionieren netzwerkweit: Der Empfänger kann auf einem anderen Server sein.

## Private Nachrichten

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/msg` | `<player> <message>` | `surf.core.command.msg` | Schickt `<player>` eine private Nachricht. Aliase: `/dm`, `/w`, `/whisper`, `/tell`, `/pm`. |
| `/reply` | `<message>` | `surf.core.command.reply` | Antwortet auf die letzte private Nachricht. Alias: `/r`. |

* `<player>` schlägt Spieler vor, die irgendwo im Netzwerk online sind. Unsichtbare Spieler (Vanish) verhalten sich wie Spieler, die offline sind.
* Dir selbst kannst du keine Nachricht schicken.
* `/reply` geht an den Spieler, mit dem du zuletzt Nachrichten getauscht hast (gesendet oder empfangen). Ist er nicht mehr online, bricht der Befehl ab.
* Hat der Empfänger die Einstellung `chat:direct-messages` ausgeschaltet, kommt die Nachricht nicht an. Mit `chat:pings` an hört er einen Ton, wenn eine Nachricht ankommt.
* Schreibst du `@<name>` in den Chat, wird der Name hervorgehoben; ein Klick darauf schlägt `/msg <name> ` vor. Siehe [Einstellungen](einstellungen-profil.md#einstellungen).
* Ein Klick auf einen Spielernamen im Chat schlägt `/msg <name> ` vor.

## Ignore-Liste

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/ignore` | – | `surf.core.command.ignore` | Zeigt die Hilfe zu `/ignore`. |
| `/ignore add` | `<player>` | `surf.core.command.ignore.add` | Setzt einen Spieler auf deine Ignore-Liste. |
| `/ignore remove` | `<player>` | `surf.core.command.ignore.remove` | Nimmt einen Spieler von der Liste. Vorgeschlagen werden nur Spieler, die du ignorierst. |
| `/ignore list` | `[page]` | `surf.core.command.ignore.list` | Zeigt deine Ignore-Liste, seitenweise. |

* `/ignore add` nimmt jeden bekannten Spieler an, auch wenn er gerade offline ist.
* Spieler mit `surf.core.chat.ignore.exempt` (Team) kannst du nicht ignorieren. Ihre Chat-Nachrichten, privaten Nachrichten und Freundschaftsanfragen erreichen dich auch dann, wenn du sie vorher ignoriert hast.

{% hint style="info" %}
Für den Clan-Chat (`/clan chat`, `/cc`, `/clanchat`) siehe [Clans](clans.md#clan-chat). Der Team-Chat (`/teamchat`, `/tc`) steht unter [Team-Befehle](team-befehle.md#chat-und-vanish).
{% endhint %}
