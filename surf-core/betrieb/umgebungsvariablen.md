---
description: >-
  Alle Umgebungsvariablen und System-Properties, die surf-core und seine Komponenten auslesen.
icon: sliders
---

# Umgebungsvariablen

surf-core liest Secrets, Verbindungsdaten und Monitoring-Einstellungen aus Umgebungsvariablen, nicht aus dem Config-Store. Änderungen greifen erst nach einem Neustart des Prozesses.

{% hint style="danger" %}
Trage Tokens, Passwörter, DSNs und Webhook-URLs nur als Umgebungsvariable ein (z. B. in Pterodactyl oder der Compose-Datei), nie in Konfigurationsdateien oder ins Repository.
{% endhint %}

**Komponenten:** P = Paper, V = Velocity, M = Minestom, MS = Microservice, L = Launcher.

## Monitoring (Logs und Metriken)

Gelesen vom Monitoring-Modul mit dem Präfix `SURF_CORE_`. Details: [Monitoring-Stack](monitoring-stack.md).

| Variable | Komponente | Default | Bedeutung |
|---|---|---|---|
| `SURF_CORE_LOKI_URL` | P, V, M, MS | – | Basis-URL von Loki (`http://<loki-host>:3100`) oder die volle Push-URL (`…/loki/api/v1/push`). **Nicht gesetzt: keine Log-Übertragung.** Nur `http`/`https` mit Host wird akzeptiert. |
| `SURF_CORE_LOKI_USER` | P, V, M, MS | – | Basic-Auth-Benutzer, wenn Loki hinter einem Reverse Proxy liegt. |
| `SURF_CORE_LOKI_PASSWORD` | P, V, M, MS | – | Basic-Auth-Passwort dazu. |
| `SURF_CORE_METRICS_PORT` | P, V, M, MS | – | Port für `GET /metrics` (auf dem Microservice zusätzlich `GET /monitoring/targets`). Gültig: 1–65535. **Nicht gesetzt: kein Metrics-Endpunkt.** |
| `SURF_CORE_METRICS_TOKEN` | P, V, M, MS | – | Bearer-Token, das der Metrics-Endpunkt verlangt. **Ohne Token startet der Endpunkt nicht**, auch wenn ein Port gesetzt ist. |
| `SURF_CORE_METRICS_ADDRESS` | P, V, M | eigene IP-Adresse + Metrics-Port | `host:port`, unter dem Prometheus den Server erreicht. Setzen, wenn die Adresse von außen anders ist (NAT, Pterodactyl-Allocation, Docker-Port-Mapping). |
| `SURF_CORE_NETWORK` | P, V, M, MS | `surf` | Wert des Labels `network` an jeder Logzeile und Metrik. Pro Netzwerk ein eigener Wert, wenn mehrere Netzwerke einen Stack teilen. |
| `SURF_CORE_SERVER_NAME` | MS | Hostname des Containers, sonst `microservice` | Label `server` des Microservice in Logs, Metriken und Fehlerberichten. |

## Fehlerberichte (GlitchTip/Sentry)

Details: [Fehlerberichte](../entwickler/fehlerberichte.md).

| Variable | Komponente | Default | Bedeutung |
|---|---|---|---|
| `SURF_CORE_SENTRY_DSN` | P, V, M, MS | – | DSN des GlitchTip-Projekts. **Nicht gesetzt: Fehler werden nur geloggt** (mit Code), aber nirgends hingeschickt. |
| `SURF_CORE_SENTRY_ENVIRONMENT` | P, V, M, MS | `production` | Environment der Events. |
| `SURF_CORE_SENTRY_RETRY_SECONDS` | P, V, M, MS | `60` | Abstand in Sekunden, in dem zwischengespeicherte Events (`plugins/surf-core-*/sentry-cache/`) erneut gesendet werden. Minimum 1. |
| `SURF_CORE_SENTRY_DEBUG` | P, V, M, MS | `false` | `true` schreibt die Diagnose-Ausgaben des Sentry-SDK ins Log. |

## Feature-Secrets

| Variable | Komponente | Default | Bedeutung |
|---|---|---|---|
| `SURF_CORE_CHAT_OPENAI_API_KEY` | P, M | leer | OpenAI-API-Key der KI-Chatmoderation. Leer: die KI-Moderation ist inaktiv. |
| `SURF_CORE_CONTENTCREATOR_TWITCH_CLIENT_ID` | P, M | leer | Twitch-Client-ID des Content-Creator-Features. |
| `SURF_CORE_CONTENTCREATOR_TWITCH_CLIENT_SECRET` | P, M | leer | Twitch-Client-Secret dazu. |
| `SURF_CORE_CONNECTION_MINECRAFT_AUTH_TOKEN` | V | leer | Token für die Account-Verknüpfung (`/link`). |

{% hint style="info" %}
Das Discord-Bot-Token des Microservice ist keine Umgebungsvariable, sondern steht in `config/social.properties` (`discord-bot-token`).
{% endhint %}

## Microservice

### Datenbankschemas

Jedes Feature legt seine Tabellen in einem eigenen PostgreSQL-Schema an. Die Werte werden einmal beim Start gelesen.

| Variable | Default | Feature |
|---|---|---|
| `SURF_CORE_SCHEMA_CORE` | `surf-core` | Spielerregister, Historien, Config-Store, Übersetzungen, Commandcontrol |
| `SURF_CORE_SCHEMA_CHAT` | `surf-chat` | Chat |
| `SURF_CORE_SCHEMA_CLAN` | `surf-clan` | Clans |
| `SURF_CORE_SCHEMA_FRIENDS` | `surf-friends` | Freunde |
| `SURF_CORE_SCHEMA_SHRIEKER` | `surf-shrieker` | Shrieker |
| `SURF_CORE_SCHEMA_SETTINGS` | `surf-settings` | Einstellungen |
| `SURF_CORE_SCHEMA_PLAYTIME` | `surf-playtime` | Spielzeit |
| `SURF_CORE_SCHEMA_DEATHMESSAGES` | `surf-death-messages` | Todesnachrichten |

{% hint style="warning" %}
Schemanamen müssen kleingeschrieben sein und dürfen weder `.` noch `"` enthalten; sonst startet der Microservice nicht. Zeigt eine Variable auf ein anderes Schema als die vorhandenen Daten, legt das Feature dort leere Tabellen an und sieht die alten Daten nicht.
{% endhint %}

### Freundschaftsanfragen

Dauern im Kotlin-Format (`30m`, `24h`, `7d`) oder ISO-8601 (`PT24H`). Werte müssen positiv und endlich sein.

| Variable | Default | Bedeutung |
|---|---|---|
| `SURF_CORE_FRIEND_REQUEST_DECLINE_COOLDOWN` | `24h` | Sperre nach einer abgelehnten Anfrage |
| `SURF_CORE_FRIEND_REQUEST_WITHDRAW_COOLDOWN` | `30m` | Sperre nach einer zurückgezogenen Anfrage |
| `SURF_CORE_FRIEND_REQUEST_COOLDOWN_ESCALATION_WINDOW` | `30d` | Zeitfenster, in dem wiederholte Ablehnungen/Rückzüge die Sperre verdoppeln |
| `SURF_CORE_FRIEND_REQUEST_MAX_COOLDOWN` | `7d` | Obergrenze der Sperre |

### Verbindungen (surf-Bibliotheken)

Diese Variablen liest nicht surf-core selbst, sondern die eingebundenen Bibliotheken surf-database, surf-rabbitmq und surf-redis. Die Namen stammen aus der Compose-Datei des [Testnetzwerks](testnetzwerk.md).

| Variable | Komponente | Bedeutung |
|---|---|---|
| `SURF_DATABASE_TYPE`, `SURF_DATABASE_HOST`, `SURF_DATABASE_PORT`, `SURF_DATABASE_NAME`, `SURF_DATABASE_USERNAME`, `SURF_DATABASE_PASSWORD`, `SURF_DATABASE_SCHEMA`, `SURF_DATABASE_LOG_LEVEL` | MS | PostgreSQL-Verbindung (`SURF_DATABASE_TYPE=POSTGRESQL`). Die Feature-Tabellen sind trotzdem über `SURF_CORE_SCHEMA_*` schema-qualifiziert. |
| `SURF_RABBITMQ_HOST`, `SURF_RABBITMQ_PORT`, `SURF_RABBITMQ_USERNAME`, `SURF_RABBITMQ_PASSWORD`, `SURF_RABBITMQ_VHOST` | P, V, M, MS | RabbitMQ-Verbindung (eine Queue `surf-core`). |
| `SURF_REDIS_HOST`, `SURF_REDIS_PORT`, `SURF_REDIS_PASSWORD` | P, V, M, MS | Redis-Verbindung. |
| `SURF_MICROSERVICE_COMMAND_SOCKET` | MS | Unix-Socket für `microservicectl`; im Docker-Image auf `/app/run/microservice.sock` gesetzt. |
| `JAVA_OPTS` | MS | Zusätzliche JVM-Flags im Docker-Image. Immer gesetzt sind `-XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError`. |

## Launcher

| Variable | Default | Bedeutung |
|---|---|---|
| `SERVER_MEMORY` | – (Pflicht) | Muss gesetzt sein, sonst bricht der Launcher ab. |
| `SERVER_PORT` | – (Pflicht) | Port des Minecraft-Servers. Der Launcher pingt `127.0.0.1:<SERVER_PORT>` alle 3 Sekunden und meldet den Server als nicht erreichbar, wenn der Ping fehlschlägt. |
| `SURF_GITHUB_TOKEN` | – | GitHub-Token für die automatischen Plugin-Updates. Hat Vorrang vor `personalAccessToken` aus `core-launcher-config.yml`. Ohne beides wird die Update-Prüfung übersprungen. |

## System-Properties

| Property | Gesetzt von | Gelesen von | Bedeutung |
|---|---|---|---|
| `LAUNCHED_BY_CORE` | Launcher (`-DLAUNCHED_BY_CORE`, automatisch an den Startbefehl angehängt) | P, V | Ist sie gesetzt, sendet der Launcher die Events „Server startet“ und „Server online“; die Plugins senden sie dann nicht selbst. `/surfcorevelocity core version` zeigt zusätzlich an, dass der Proxy über den Launcher läuft. |

## Monitoring-Stack (`infra/monitoring/.env`)

Die Variablen des Monitoring-Stacks selbst (Prometheus, Loki, Grafana, Alertmanager, Alloy) stehen in [Monitoring-Stack](monitoring-stack.md#variablen-der-env).
