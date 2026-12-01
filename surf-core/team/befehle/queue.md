---
description: >-
  Warteschlangen verwalten mit /surfcore queue und /surfcorevelocity queue:
  Einträge ansehen, Spieler ein- und ausreihen, pausieren und reparieren.
icon: people-line
---

# Warteschlangen

Ohne `[server]` gilt eine Aktion für die Warteschlange des Servers, auf dem du den Befehl ausführst.

## `/surfcore queue` (Paper, Minestom)

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore queue reload` | – | `surf.core.admin.queue.reload` | Lädt die Warteschlangen-Konfiguration neu |
| `/surfcore queue list` | `[server] [page]` | `surf.core.admin.queue.list` | Zeigt die Spieler einer Warteschlange |
| `/surfcore queue info` | `<player> [server]` | `surf.core.admin.queue.info` | Zeigt den Eintrag eines Spielers |
| `/surfcore queue enqueue` | `<player> [server] [priority]` | `surf.core.admin.queue.enqueue` | Reiht einen Spieler in eine Warteschlange ein |
| `/surfcore queue dequeue` | `<player> [server]` | `surf.core.admin.queue.dequeue` | Entfernt einen Spieler aus einer Warteschlange |
| `/surfcore queue clear` | `[server]` | `surf.core.admin.queue.clear` | Leert eine Warteschlange |
| `/surfcore queue cleanup` | `[server]` | `surf.core.admin.queue.cleanup` | Entfernt abgelaufene Einträge |
| `/surfcore queue fix` | `[server]` | `surf.core.admin.queue.fix` | Repariert eine hängende Warteschlange |
| `/surfcore queue pause` | `[server]` | `surf.core.admin.queue.pause` | Pausiert eine Warteschlange |
| `/surfcore queue resume` | `[server]` | `surf.core.admin.queue.resume` | Setzt eine Warteschlange fort |
| `/surfcore queue status` | `[server]` | `surf.core.admin.queue.status` | Zeigt, ob eine Warteschlange pausiert ist |
| `/surfcore queue metrics` | `snapshot` | `surf.core.admin.queue.metrics` | Zeigt eine Momentaufnahme der Metriken |

{% hint style="info" %}
Laufende Warteschlangen-Metriken siehst du in Grafana, siehe [Dashboards](../../betrieb/dashboards.md).
{% endhint %}

## `/surfcorevelocity queue` (Velocity)

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcorevelocity queue reload` | – | `surf.core.admin.queue.reload` | Lädt die Warteschlangen-Konfiguration des Proxys neu |
| `/surfcorevelocity queue pause` | `<server>` | `surf.core.admin.queue.pause` | Pausiert eine Warteschlange |
| `/surfcorevelocity queue resume` | `<server>` | `surf.core.admin.queue.resume` | Setzt eine Warteschlange fort |
| `/surfcorevelocity queue status` | `<server>` | `surf.core.admin.queue.status` | Zeigt, ob eine Warteschlange pausiert ist |

Die Konfiguration liegt im Config-Store unter dem Feature `queue`: Abschnitt `server` für Paper und Minestom, Abschnitt `proxy` für Velocity (siehe [Konfiguration](../konfiguration.md)).
