---
description: >-
  Unsichtbar werden und zuschauen mit /vanish bzw. /surfcore vanish, inklusive
  Sichtbarkeitsstufen über Permissions.
icon: eye-slash
---

# Vanish

Vanish gibt es auf **Paper**.

## Befehle

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/vanish`, `/v` | – | `surf.core.team.vanish` | Macht dich unsichtbar oder wieder sichtbar |
| `/vanish spectate` | – | `surf.core.team.vanish` | Schaltet den Zuschauermodus an oder aus |
| `/surfcore vanish toggle` | – | `surf.core.team.vanish` | Langform von `/vanish` |
| `/surfcore vanish spectate` | – | `surf.core.team.vanish` | Langform von `/vanish spectate` |
| `/surfcore vanish reload` | – | `surf.core.admin.vanish.reload` | Lädt die Vanish-Konfiguration neu |

`toggle` und `spectate` kannst du nur als Spieler ausführen. Für die Langform brauchst du zusätzlich `surf.core.admin`.

## Wer sieht unsichtbare Spieler?

| Permission | Wirkung |
| --- | --- |
| `surf.core.vanish.bypass` | Sieht alle unsichtbaren Spieler, unabhängig von ihrer Stufe |
| `surf.core.vanish.priority.<n>` | Sieht unsichtbare Spieler bis zur eigenen Stufe `<n>` |
| `surf.core.vanish.save-fly-state` | Behält den Flugmodus beim Verschwinden und Wiederauftauchen |

Für alle anderen verhält sich ein unsichtbarer Spieler wie offline: Er wird in keinem Spieler-Argument vorgeschlagen, und die Eingabe seines Namens liefert dieselbe Antwort wie bei einem unbekannten Spieler.
