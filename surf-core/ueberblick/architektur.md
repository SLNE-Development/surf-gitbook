---
description: >-
  Wie surf-core aufgebaut ist: Plattform-Plugins, Microservice, Redis, RabbitMQ, Datenbank, Standalone-Modus und Module.
icon: sitemap
---

# Architektur

surf-core ist die gemeinsame Basis des Netzwerks. Es bündelt Server- und Spielerregister, Spielerdaten und alle Netzwerk-Features (Chat, Freunde, Clans, Tab-Liste, Queue, Essentials, Wartung, …) in **einem Plugin pro Plattform** und **einem Microservice**. Andere Plugins sprechen surf-core über die öffentliche API an (`SurfCoreApi`, `SurfPlayer` und die Feature-APIs, siehe [surf-core-api.md](../entwickler/surf-core-api.md)).

## Plattformen und Artefakte

| Artefakt | Läuft auf | Inhalt |
| --- | --- | --- |
| `surf-core-paper` | Paper-Server | Plugin mit allen Paper-Features |
| `surf-core-velocity` | Velocity-Proxy | Plugin mit allen Proxy-Features (Login, Wartung, Premium, Queue-Anzeige, …) |
| `surf-core-minestom` | Minestom-Server | Plugin mit allen Minestom-Features |
| `surf-core-microservice` | eigener Prozess | der einzige Microservice: Datenbankzugriff und RPC-Dienste für alle Features |
| `surf-core-placeholder-expansion` | Velocity (Expansion-Ordner von MiniPlaceholders) | MiniPlaceholders-Expansion für die Clan-Platzhalter; auf Paper registriert `surf-core-paper` sie selbst, dort wird das Jar nicht gebraucht |
| `surf-core-launcher-server` | Wrapper um einen Server-Prozess | startet den Minecraft-Server, prüft optional Plugin-Updates aus GitHub-Releases und meldet Start/Online des Servers über Redis |

Welche Features auf welcher Plattform laufen, steht in [features.md](features.md).

Für Plugin-Entwickler werden diese Bibliotheken veröffentlicht (Einbindung: [Entwickler](../entwickler/README.md)):

| Artefakt | Inhalt |
| --- | --- |
| `surf-core-api-common` | plattformunabhängige API (`SurfCoreApi`, `SurfPlayer`, Feature-APIs, Events) |
| `surf-core-api-paper` / `-velocity` / `-minestom` | Plattform-Helfer, z. B. `Player.surfPlayer` und die Befehlsargumente `playerArgument` / `offlinePlayerArgument` |
| `surf-core-monitoring` | Logs, Metriken und Fehlerberichte (öffentliche API `dev.slne.surf.monitoring.api`) |

## Datenfluss

```mermaid
flowchart LR
    subgraph Netzwerk
        V[Velocity<br/>surf-core-velocity]
        P[Paper<br/>surf-core-paper]
        M[Minestom<br/>surf-core-minestom]
    end
    R[(Redis<br/>surf-core)]
    Q[[RabbitMQ<br/>Queue surf-core]]
    MS[surf-core-microservice]
    DB[(PostgreSQL)]

    V <-- Events, Requests,<br/>Sync-Maps --> R
    P <-- Events, Requests,<br/>Sync-Maps --> R
    M <-- Events, Requests,<br/>Sync-Maps --> R
    V -- RPC --> Q
    P -- RPC --> Q
    M -- RPC --> Q
    Q --> MS
    MS --> DB
    MS -- Änderungsmeldungen<br/>surf-core:changes --> R
```

Jeder Prozess (jedes Plugin und der Microservice) öffnet genau **eine** RabbitMQ- und **eine** Redis-Verbindung, beide mit dem Namen `surf-core`. Alle Features eines Plugins teilen sich diese Verbindungen.

### Microservice

Der Microservice `surf-core-microservice` ist der einzige Prozess mit Datenbankzugriff. Die Plugins öffnen selbst keine Datenbankverbindung, sondern rufen seine RPC-Dienste über RabbitMQ auf.

Er hostet immer alle seine Module, unabhängig von den Feature-Switches der Server:

| Modul | Aufgabe |
| --- | --- |
| `player` | Spielerregister und -historie (Namen, IPs, Skins, first/last seen) |
| `config` | Config-Store (`config_entries`) mit den Scopes `global`, `category:<c>`, `server:<s>` |
| `i18n` | Übersetzungen |
| `settings`, `playtime`, `chat`, `clan`, `friends` | Daten der jeweiligen Features |
| `connection` | Discord-/Twitch-Verknüpfungen (Tabelle `public.account`) |
| `deathmessages` | gespeicherte Tode |
| `commandcontrol` | Commandcontrol-Gruppen und Allow-Lists |
| `shrieker` | Report-Speicher (nur Tabellen, noch keine RPC-Dienste) |

Seine Konfigurationsdateien liegen im Ordner `config/` neben dem Prozess.

### RabbitMQ: RPC zum Microservice

RabbitMQ verbindet die Plugins (Paper, Velocity, Minestom) mit dem Microservice. Jeder Dienst ist ein `@RpcService`-Interface in `core-common`, das der Microservice implementiert. Anfragen laufen nach `requestTimeoutSeconds` ab (Standard 60 s). Befehle warten höchstens 10 s und antworten dann mit „Der Dienst ist gerade nicht erreichbar. Bitte versuche es später erneut.“

### Redis: Live-Daten zwischen den Servern

Redis verbindet die Plugins untereinander:

- **Events und Requests** zwischen Servern und Proxy (z. B. Server-Transfers, Join-Checks, Clan- und Freundesnachrichten).
- **Sync-Strukturen**: z. B. `surf-core:player:players` (alle Online-Spieler mit Server und Proxy), `surf-core:server:servers` und `surf-core:server:proxies` (das Server- und Proxy-Register).
- **Caches und Zustände**, z. B. der Wartungsstatus.
- **Änderungskanal** `surf-core:changes`: Wer Config, Feature-Switches, Übersetzungen oder Commandcontrol-Gruppen ändert, meldet das dort; jeder betroffene Server lädt neu. Der Microservice nutzt Redis nur für diesen Kanal. Details: [Change-Events](../entwickler/change-events.md).

Alle Schlüssel folgen dem Muster `surf-core:<feature>:<name>`.

{% hint style="warning" %}
Das Protokoll (Redis-Nachrichten und RPC) ist intern. Alle Server und der Microservice müssen dieselbe surf-core-Version laufen lassen; das Netzwerk wird als Ganzes neu gestartet.
{% endhint %}

### Datenbank

PostgreSQL, angesprochen nur vom Microservice. Jedes Feature hat ein eigenes Schema; die Tabellen werden beim Start angelegt, falls sie fehlen. Die Schemanamen lassen sich per Umgebungsvariable ändern:

| Feature | Standard-Schema | Umgebungsvariable |
| --- | --- | --- |
| core (Spieler, Historie, Übersetzungen) | `surf-core` | `SURF_CORE_SCHEMA_CORE` |
| chat | `surf-chat` | `SURF_CORE_SCHEMA_CHAT` |
| clan | `surf-clan` | `SURF_CORE_SCHEMA_CLAN` |
| friends | `surf-friends` | `SURF_CORE_SCHEMA_FRIENDS` |
| shrieker | `surf-shrieker` | `SURF_CORE_SCHEMA_SHRIEKER` |
| settings | `surf-settings` | `SURF_CORE_SCHEMA_SETTINGS` |
| playtime | `surf-playtime` | `SURF_CORE_SCHEMA_PLAYTIME` |
| deathmessages | `surf-death-messages` | `SURF_CORE_SCHEMA_DEATHMESSAGES` |

Schemanamen müssen kleingeschrieben sein und dürfen weder `.` noch `"` enthalten. Alle Umgebungsvariablen: [Umgebungsvariablen](../betrieb/umgebungsvariablen.md).

## Start eines Plugins

Paper, Velocity und Minestom starten gleich:

1. `config.yml` im Plugin-Ordner (z. B. `plugins/surf-core-paper/config.yml`) lesen: `server-name`, `server-display-name`, `server-category`.
2. RabbitMQ verbinden.
3. Config-Store starten: alle Einträge für diesen Server per RPC laden. Ist der Microservice nicht erreichbar (10 s), startet der Server aus der Kopie `cache/config.json`.
4. [Feature-Switches](features.md#feature-switches) auswerten: festlegen, welche Features auf diesem Server laufen.
5. `onLoad` aller aktiven Features, dann Redis verbinden und den Server registrieren.
6. `onEnable` aller aktiven Features, danach den Admin-Befehl (`/surfcore` bzw. `/surfcorevelocity`) registrieren.

Beim Herunterfahren werden die Features in umgekehrter Reihenfolge beendet.

## Standalone-Modus (Server ohne Proxy)

Ein Paper-Server ohne Velocity davor (z. B. ein Build-Server) setzt in seiner `config.yml`:

```yaml
standalone: true
```

Dann gilt:

- Der Server legt die Netzwerk-Sitzung eines Spielers beim Verbinden selbst an (über den Microservice, Zeitlimit 5 s) und schließt sie, wenn die Verbindung endet. Ohne Standalone wartet er auf die Sitzung, die der Proxy angelegt hat.
- Join-Requirements prüft der Server selbst, da kein Proxy vorab prüft.
- Aktionen, die einen Proxy brauchen (Serverwechsel, Transfers, `/send`, `/hub`, Queue-Transfers), antworten mit einer Meldung statt zu scheitern. In der API liefern `send(server)` / `send(proxy)` den Status `NO_PROXY`; `SurfCoreApi.isStandalone` ist `true`.
- Microservice, Redis und RabbitMQ braucht der Server trotzdem. Seine Spieler erscheinen in der netzwerkweiten Spielerliste.

{% hint style="danger" %}
`standalone: true` nur auf Servern ohne Proxy setzen. Ein Standalone-Server hinter einem Proxy würde Spieler ein zweites Mal registrieren. Standard ist `false`; die Option gibt es nur auf Paper.
{% endhint %}

## Module im Repository

| Verzeichnis | Artefakt | Inhalt |
| --- | --- | --- |
| `api/common` | `surf-core-api-common` | öffentliche, plattformunabhängige API, Paket `dev.slne.surf.core.api.<feature>` |
| `api/paper`, `api/velocity`, `api/minestom` | `surf-core-api-<plattform>` | öffentliche Plattform-API |
| `core/core-common` | `surf-core-core-common` | gemeinsame Verträge: RPC-Interfaces, Redis-Schlüssel, Config-Scopes, Permissions (`CorePermissions`) |
| `core/core-client` | `surf-core-core-client` | Client-Logik, die alle Plattform-Plugins teilen: die Redis- und RabbitMQ-Verbindung, Config-Store, Feature-Switches, gemeinsame Befehle |
| `runtime/paper`, `runtime/velocity`, `runtime/minestom` | `surf-core-paper` / `-velocity` / `-minestom` | die Plattform-Plugins, ein Unterpaket pro Feature |
| `runtime/microservice` | `surf-core-microservice` | der Microservice, ein Modul pro Feature |
| `runtime/placeholder-expansion` | `surf-core-placeholder-expansion` | MiniPlaceholders-Expansion |
| `runtime/launcher`, `runtime/launcher-api` | `surf-core-launcher-server`, `surf-core-launcher-api` | Server-Launcher |
| `monitoring` | `surf-core-monitoring` | Logs (Loki), Metriken (Prometheus), Fehlerberichte; unabhängig vom Rest von surf-core |

Quellcode: [SLNE-Development/surf-player (Branch `feat/surf-core`)](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/README.md).

## Weiter

- [Features und Feature-Switches](features.md)
- [Glossar](glossar.md)
- [Deployment](../betrieb/README.md) und [Monitoring-Stack](../betrieb/monitoring-stack.md)
