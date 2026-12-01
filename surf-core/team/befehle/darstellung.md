---
description: >-
  Admin-Aktionen für Nametags, Tablist, Content Creator, Minimap-Mods, Bitmap-Texte
  und verknüpfte Konten.
icon: palette
---

# Darstellung & Integrationen

Die `/surfcore`-Aktionen auf dieser Seite gibt es auf **Paper** und **Minestom**, `connection` nur auf **Velocity**.

## Nametag und Tablist

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore nametag reload` | – | `surf.core.admin.nametag.reload` | Lädt die Nametag-Konfiguration neu |
| `/surfcore tab reload` | – | `surf.core.admin.tab.reload` | Lädt die Tablist-Konfiguration neu |

Beide Konfigurationen liegen im Config-Store (Features `nametag` und `tab`). Änderungen mit `/surfcore config set` wirken sofort, `reload` liest die Werte auf diesem Server neu aus dem Config-Store; das brauchst du nur nach Änderungen direkt in der Datenbank ohne Change-Event (siehe [Konfiguration](../konfiguration.md)).

## Content Creator

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore contentcreator reload` | – | `surf.core.admin.contentcreator.reload` | Lädt die Content-Creator-Konfiguration neu |
| `/surfcore contentcreator debug` | `live\|offline` | `surf.core.admin.contentcreator.debug` | Setzt deinen eigenen Twitch-Live-Status zum Testen |

## Minimap-Mods

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore minimap reload` | – | `surf.core.admin.minimap.reload` | Lädt die Minimap-Konfiguration neu |
| `/surfcore minimap info` | `<player>` | `surf.core.admin.minimap.info` | Zeigt, was ein Spieler auf diesem Server von den Karten-Mods bekommt |

Die Konfiguration liegt im Config-Store unter dem Feature `minimap` mit den Abschnitten `config`, `xaero`, `journeymap` und `voxelmap`.

## Bitmap-Texte

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore bitmap translate` | `<foreground> <shadow> <background> <affix> <text>` | `surf.core.admin.bitmap.translate` | Übersetzt einen Text in Bitmap-Zeichen |
| `/surfcore bitmap head` | `<player> [scale]` | `surf.core.admin.bitmap.head` | Zeigt den Kopf eines Spielers als Bitmap |

## Verknüpfte Konten (Velocity)

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcorevelocity connection reload` | – | `surf.core.admin.connection.reload` | Lädt die Connection-Konfiguration neu |
| `/surfcorevelocity connection lookup` | `<player>` | `surf.core.admin.connection.lookup` | Zeigt die verknüpften Twitch- und Discord-Konten eines Spielers |
