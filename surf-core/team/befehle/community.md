---
description: >-
  Admin-Aktionen für Clans, Freunde, Spielzeit und Einstellungen.
icon: users
---

# Community-Features

## Clans

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore clan reload` | – | `surf.core.admin.clan.reload` | Lädt die Clan-Konfiguration neu |
| `/surfcore clan invalidatecaches` | – | `surf.core.admin.clan.invalidatecaches` | Leert alle Clan-Caches |
| `/surfcore clan delete` | `<clan>` | `surf.core.admin.clan.delete` | Löscht einen Clan |
| `/surfcorevelocity clan reload` | – | `surf.core.admin.clan.reload` | Lädt die Clan-Konfiguration des Proxys neu |

Die `/surfcore`-Aktionen gibt es auf Paper und Minestom. Welche Teile des Clan-Tags ein Clan-Besitzer einfärben darf, steuern die Perks `surf.core.clan.color.foreground`, `….background` und `….shadow`.

## Freunde

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore friends cooldown clear` | `<player> [target]` | `surf.core.admin.friends.cooldown` | Löscht die Freundschaftsanfrage-Cooldowns eines Spielers (mit `target` nur gegenüber diesem Spieler) |

Paper und Minestom. Wer `surf.core.friends.cooldown.bypass` hat, unterliegt keinem Cooldown für Freundschaftsanfragen.

## Spielzeit

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore playtime reload` | – | `surf.core.admin.playtime.reload` | Lädt die Playtime-Konfiguration neu |
| `/surfcore playtime recalculate` | `[player]` | `surf.core.admin.playtime.recalculate` | Berechnet die Login-Streak eines Spielers neu, ohne Spieler die aller Spieler |
| `/surfcore playtime pause create` | `<from> <to>` | `surf.core.admin.playtime.pause` | Legt eine Streak-Pause an |
| `/surfcore playtime pause delete` | `<id>` | `surf.core.admin.playtime.pause` | Löscht eine Streak-Pause |
| `/surfcore playtime pause list` | – | `surf.core.admin.playtime.pause` | Zeigt alle Streak-Pausen |

Paper und Minestom. Datumsangaben für `<from>` und `<to>` schreibst du als `dd.MM.yyyy` (z. B. `24.12.2026`) oder ISO (`2026-12-24`). Die Spielzeit anderer Spieler mit `/playtime <player>` sehen nur Spieler mit `surf.core.playtime.others`.

## Einstellungen

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore settings refresh` | – | `surf.core.admin.settings.refresh` | Lädt alle Einstellungen neu |
| `/surfcore settings list` | – | `surf.core.admin.settings.list` | Zeigt alle verfügbaren Einstellungen |
| `/surfcorevelocity settings refresh` | – | `surf.core.admin.settings.refresh` | Lädt alle Einstellungen auf dem Proxy neu |
| `/surfcorevelocity settings list` | – | `surf.core.admin.settings.list` | Zeigt alle verfügbaren Einstellungen |

`settings list` zeigt die Einstellungen, die dieser Server deklariert, und getrennt davon die, die nur aus der Datenbank bekannt sind (angelegt von Plugins auf anderen Servern).
