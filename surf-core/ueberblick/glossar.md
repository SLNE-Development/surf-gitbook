---
description: >-
  Die wichtigsten Begriffe von surf-core in einem Satz.
icon: book
---

# Glossar

| Begriff | Bedeutung |
| --- | --- |
| **Feature** | Ein Teil eines Plattform-Plugins mit festem Namen (z. B. `chat`, `tab`), der eigene Befehle, Listener und Konfiguration mitbringt. Siehe [Features](features.md). |
| **Feature-Switch** | Eintrag im Config-Store unter `features`, der ein Feature pro Server, Kategorie oder global an- oder abschaltet. Wirkt beim nächsten Neustart. |
| **`FeatureDisabledException`** | Wird bei jedem Aufruf der API eines Features geworfen, das auf diesem Server abgeschaltet ist. |
| **Microservice** | Der Prozess `surf-core-microservice`: der einzige mit Datenbankzugriff, erreichbar per RPC über RabbitMQ. Siehe [Architektur](architektur.md#microservice). |
| **RPC** | Anfrage eines Plugins an den Microservice über RabbitMQ (z. B. Spieler suchen, Config setzen). |
| **Config-Store** | Die Konfiguration aller Features in der Datenbank, mit den Scopes `global`, `category:<c>` und `server:<s>`. Siehe [Konfiguration](../team/konfiguration.md). |
| **Scope** | Geltungsbereich eines Config-Eintrags: `global`, `category:<kategorie>` oder `server:<servername>`. Der spezifischste gewinnt. |
| **Kategorie** | Gruppe von Servern, gesetzt als `server-category` in der `config.yml` des Plugins (z. B. `event`). |
| **Änderungskanal** | Der Redis-Kanal `surf-core:changes`, über den Änderungen an Config, Switches, Übersetzungen und Commandcontrol-Gruppen gemeldet werden. Siehe [Change-Events](../entwickler/change-events.md). |
| **`SurfPlayer`** | Ein Spieler im Netzwerk, online oder offline, identifiziert über seine UUID. Siehe [SurfPlayer](../entwickler/surf-player.md). |
| **Netzwerk-Sitzung** | Der Eintrag eines Online-Spielers in Redis (u. a. aktueller Server und Proxy). Der Proxy legt ihn beim Login an, auf einem Standalone-Server der Server selbst. |
| **Join-Requirement** | Zugangsprüfung beim Betreten eines Servers oder des Netzwerks (z. B. `whitelist`, `max-players`, `maintenance`, `discord-link`). Siehe [Zugang](../team/zugang.md) und [Join-Requirements](../entwickler/join-requirements.md). |
| **Standalone-Modus** | `standalone: true` in der `config.yml` eines Paper-Servers ohne Proxy davor. Siehe [Architektur](architektur.md#standalone-modus-server-ohne-proxy). |
| **Admin-Befehl** | `/surfcore` auf Paper und Minestom, `/surfcorevelocity` auf Velocity; jedes Feature hängt seine Unterbefehle darunter. Siehe [Team](../team/README.md). |
