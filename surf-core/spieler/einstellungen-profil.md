---
description: >-
  Persönliche Einstellungen, das Profil-Menü und die Spielzeit.
icon: sliders
---

# Einstellungen, Profil und Spielzeit

`/settings`, `/profile` und `/playtime` gibt es auf **Paper** und **Minestom**.

## Einstellungen

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/settings` | – | `surf.core.command.settings` | Öffnet das Einstellungs-Menü. |
| `/settings help` | – | `surf.core.command.settings` | Zeigt die Hilfe zu `/settings`. |
| `/settings toggle` | `<setting> [state]` | `surf.core.command.settings.toggle` | Schaltet eine An/Aus-Einstellung um. Mit `state` (`on` oder `off`) setzt du sie gezielt. |
| `/settings info` | `<setting>` | `surf.core.command.settings.info` | Zeigt den aktuellen Wert einer Einstellung. |

* `<setting>` ist der Schlüssel einer Einstellung, z. B. `friend:requests`; der Befehl schlägt die bekannten Einstellungen vor.
* `state` nimmt `on`, `enable`, `true` bzw. `off`, `disable`, `false` an; vorgeschlagen werden `on` und `off`.
* `/settings toggle` funktioniert nur für An/Aus-Einstellungen. Einstellungen mit mehreren Werten (`chat:advancement-messages`, `language:override`) änderst du im Menü.

### Das Menü

`/settings` zeigt zuerst die Kategorien **Chat**, **Clan**, **Freunde**, **Lobby** und **Allgemein**. Ein Klick auf eine Kategorie öffnet ihre Einstellungen. Ein Klick auf eine Einstellung wählt den nächsten Wert; der gewählte Wert ist mit `»` markiert. Gespeichert wird beim Schließen des Menüs. Der rote Button führt zurück zu den Kategorien.

### Einstellungen von surf-core

| Einstellung | Standard | Werte | Wirkung |
|---|---|---|---|
| `chat:pings` | an | an/aus | Ton bei privaten Nachrichten und wenn dich jemand im Chat mit `@<name>` erwähnt. |
| `chat:direct-messages` | an | an/aus | Ob du private Nachrichten (`/msg`) bekommst. |
| `chat:connection-messages` | an | an/aus | Join- und Quit-Nachrichten anderer Spieler. |
| `chat:death-messages` | an | an/aus | Todesnachrichten im Chat (Paper). |
| `chat:advancement-messages` | `ALL` | `ALL`, `OWN`, `NONE` | Fortschritts-Nachrichten: von allen, nur deine eigenen, keine (Paper). |
| `clan:invites` | an | an/aus | Ob du Clan-Einladungen bekommst. |
| `clan:chat-messages` | an | an/aus | Ob du den Clan-Chat siehst. |
| `friend:requests` | an | an/aus | Ob du Freundschaftsanfragen bekommst. |
| `friend:request-notifications` | an | an/aus | Nachricht bei einer neuen Freundschaftsanfrage. |
| `friend:notifications` | an | an/aus | Meldung, wenn ein Freund auf deinem Server online oder offline geht. |
| `friend:sounds` | an | an/aus | Töne zu Freundes-Meldungen. |
| `nametag:show-nametags` | an | an/aus | Ob du die Nametags anderer Spieler siehst. |
| `queue:auto-queue-after-reconnect` | an | an/aus | Ob du nach einem Reconnect automatisch wieder in die Warteschlange kommst. |
| `lobby:scroll-sound` | aus | an/aus | Scroll-Ton in der Lobby. |
| `language:override` | `AUTO` | `AUTO`, `DE`, `EN` | Sprache der Texte: wie dein Client, immer Deutsch oder immer Englisch. |

Andere Plugins können eigene Einstellungen anlegen; sie erscheinen ebenfalls bei `/settings toggle` und `/settings info`.

## Profil

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/profile` | – | `surf.core.command.profile` | Öffnet dein Profil-Menü. |

Das Menü zeigt deinen Kopf mit Rang, aktueller Sitzungsdauer und weiteren Angaben sowie zwei Buttons:

* **Freunde** öffnet eine Freundesansicht. Der Button reagiert nur mit `surf.core.command.friend.list`.
* **Einstellungen** öffnet das Einstellungs-Menü wie `/settings`.

## Spielzeit

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/playtime` | `[player]` | `surf.core.command.playtime` | Zeigt deine Spielzeit und deinen Login-Streak. Alias: `/pt`. |

`[player]` zeigt die Spielzeit eines anderen Spielers, auch offline. Das Argument gibt es nur mit der Perk-Permission `surf.core.playtime.others`.
