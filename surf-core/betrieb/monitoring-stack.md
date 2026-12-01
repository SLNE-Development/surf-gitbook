---
description: >-
  Aufsetzen des Monitoring-Stacks aus infra/monitoring (Prometheus, Loki, Alertmanager, Grafana,
  Alloy) und Anbindung der surf-core-Prozesse.
icon: gauge
---

# Monitoring-Stack

Der Stack in [`infra/monitoring/`](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/infra/monitoring) sammelt die Logs aller surf-core-Prozesse in **Loki**, ihre Metriken in **Prometheus**, zeigt beides in **Grafana** und schickt Alerts über **Alertmanager** an einen Discord-Kanal. Wie du eigene Metriken und Events aus einem Plugin schreibst, steht unter [Monitoring für Entwickler](../entwickler/monitoring.md).

```
Paper / Velocity / Minestom / Microservice
  ├── Logzeilen ──push──▶ Loki (/loki/api/v1/push, optional hinter Basic-Auth-Proxy)
  └── GET /metrics ◀──scrape── Prometheus ──▶ Alertmanager ──▶ Discord
         ▲                         │
         └── Targets aus GET /monitoring/targets des Microservice
Grafana liest Prometheus, Loki und Alertmanager.
Alloy schickt die Container-Ausgabe von Postgres, Redis, RabbitMQ und des Stacks an Loki.
```

## Dienste

| Dienst | Image | Veröffentlicht (Default) | Aufgabe |
|---|---|---|---|
| `prometheus` | `prom/prometheus:v3.15.1` | `PROMETHEUS_PUBLISH` (`127.0.0.1:9090`) | scrapt Microservice und Server, wertet die Alert-Regeln aus |
| `loki` | `grafana/loki:3.7.9` | `LOKI_PUBLISH` (`127.0.0.1:3100`) | Log-Speicher (Single Instance, TSDB-Schema v13, Structured Metadata) |
| `alertmanager` | `prom/alertmanager:v0.34.2` | – | leitet Alerts an Discord |
| `grafana` | `grafana/grafana:13.2.5` | `GRAFANA_PUBLISH` (`127.0.0.1:3000`) | Dashboards im Ordner „surf-core“ |
| `alloy` | `grafana/alloy:v1.11.0` | – | Container-Logs der Infrastruktur auf dem Monitoring-Host |

Alle Dienste laufen im Compose-Netz `monitoring` mit `no-new-privileges`; die Konfiguration ist read-only eingebunden, die Daten liegen in den Volumes `prometheus-data`, `loki-data`, `alertmanager-data`, `grafana-data` und `alloy-data`.

## Aufsetzen

1. Repository auf den Monitoring-Host holen und in den Ordner wechseln:

   ```shell
   cd infra/monitoring
   cp .env.example .env
   ```

2. **Jeden Wert in `.env` setzen** (Tabelle unten). Secrets erzeugst du mit `openssl rand -hex 32`. Die `.env` gehört nie ins Repository.
3. Stack starten:

   ```shell
   docker compose up -d
   ```

4. Grafana hinter einen Reverse Proxy mit TLS auf `GRAFANA_PUBLIC_URL` stellen. Anmeldung mit `GRAFANA_ADMIN_USER`/`GRAFANA_ADMIN_PASSWORD`; anonymer Zugriff und Registrierung sind aus.
5. Die surf-core-Prozesse anbinden (nächster Abschnitt).
6. Prüfen: Prometheus → *Status → Targets* listet jeden Server im Job `surf-core` als `UP`, das Dashboard *Network* zeigt Spieler, *Logs and errors* zeigt Zeilen jedes Servers.

### Variablen der `.env`

| Variable | Default | Bedeutung |
|---|---|---|
| `TZ` | `Europe/Berlin` | Zeitzone aller Container |
| `SURF_CORE_METRICS_TOKEN` | – (Pflicht) | Bearer-Token für jedes `/metrics` und `/monitoring/targets`. Muss gleich dem `SURF_CORE_METRICS_TOKEN` aller Server und des Microservice sein. |
| `SURF_CORE_MICROSERVICE_METRICS_TARGET` | – (Pflicht) | `host:port` des Metrics-Ports des Microservice, so wie der Prometheus-Container ihn erreicht |
| `SURF_CORE_NETWORK` | `surf` | Label `network` des Microservice-Targets; derselbe Wert wie auf den Prozessen |
| `PROMETHEUS_RETENTION` | `30d` | Aufbewahrung der Metriken |
| `PROMETHEUS_PUBLISH` | `127.0.0.1:9090` | wo die Prometheus-UI auf dem Host veröffentlicht wird |
| `LOKI_RETENTION` | `720h` | Aufbewahrung der Logs (30 Tage) |
| `LOKI_INGESTION_RATE_MB` / `LOKI_INGESTION_BURST_MB` | `16` / `32` | Ingestion-Limit des einen Tenants (das ganze Netzwerk) in MB/s |
| `LOKI_PUBLISH` | `127.0.0.1:3100` | wo die Push-API veröffentlicht wird |
| `ALERTMANAGER_DISCORD_WEBHOOK_URL` | – (Pflicht) | Discord-Kanal-Webhook für die Alerts |
| `GRAFANA_PUBLIC_URL` | – (Pflicht) | externe URL von Grafana |
| `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` | – (Pflicht) | Admin-Account von Grafana |
| `GRAFANA_PUBLISH` | `127.0.0.1:3000` | wo Grafana auf dem Host veröffentlicht wird |
| `ALLOY_CONTAINER_REGEX` | `.*(postgres\|redis\|rabbitmq\|prometheus\|loki\|alertmanager\|grafana\|alloy).*` | Container-Namen, deren Ausgabe Alloy an Loki schickt |

### Wie die Secrets in die Dienste kommen

Prometheus und Alertmanager können keine Umgebungsvariablen in ihrer Konfiguration lesen. Ihre Entrypoints schreiben die Werte beim Start in Dateien mit `umask 077`:

- Prometheus: Token nach `/tmp/metrics-token` (`credentials_file`). `prometheus/prometheus.yml` ist ein Template; der Entrypoint ersetzt `__SURF_CORE_MICROSERVICE_METRICS_TARGET__` und `__SURF_CORE_NETWORK__` und startet Prometheus mit `/tmp/prometheus.yml`.
- Alertmanager: Webhook nach `/tmp/discord-webhook-url` (`webhook_url_file`).
- Loki liest seine Variablen über `-config.expand-env=true`, Alloy über `sys.env`.

## surf-core-Prozesse anbinden

Setze auf **jedem** Paper-, Velocity- und Minestom-Server und auf dem Microservice (Details in [Umgebungsvariablen](umgebungsvariablen.md#monitoring-logs-und-metriken)):

| Variable | Wert |
|---|---|
| `SURF_CORE_LOKI_URL` | `http://<monitoring-host>:3100` (oder die URL des Basic-Auth-Proxys) |
| `SURF_CORE_LOKI_USER`, `SURF_CORE_LOKI_PASSWORD` | nur bei Loki hinter Reverse Proxy |
| `SURF_CORE_METRICS_PORT` | ein freier Port (unter Pterodactyl eine zusätzliche Allocation) |
| `SURF_CORE_METRICS_TOKEN` | derselbe Wert wie in der `.env` |
| `SURF_CORE_METRICS_ADDRESS` | `<node-adresse>:<allocation>`, wenn Prometheus den Server nicht unter seiner eigenen IP erreicht |
| `SURF_CORE_NETWORK` | Netzwerkname, Default `surf` |
| `SURF_CORE_SERVER_NAME` | nur Microservice, optional |

Ohne `SURF_CORE_LOKI_URL` werden keine Logs verschickt; ohne Port **oder** Token startet kein Metrics-Endpunkt.

### Service Discovery

Jeder Server trägt seine Metrics-Adresse in seinen Eintrag im Server-Register ein. Der Microservice liefert unter `GET /monitoring/targets` (auf seinem Metrics-Port, gleiches Token) eine Target-Gruppe pro Server im HTTP-SD-Format von Prometheus, mit den Labels `network`, `platform`, `server`, `category`.

| Job | Ziel | Bemerkung |
|---|---|---|
| `surf-core-microservice` | `SURF_CORE_MICROSERVICE_METRICS_TARGET` (statisch) | Labels `network`, `platform=microservice` |
| `surf-core` | alle Server aus `/monitoring/targets`, Refresh alle 30 s | `instance` wird auf den Servernamen gesetzt |
| `prometheus`, `alertmanager`, `loki`, `grafana`, `alloy` | der Stack selbst | – |

Beide surf-core-Jobs nutzen `honor_labels: true`: Die Prozesse liefern `network`, `platform`, `server` und `category` an jeder Serie selbst mit. Ein sauber gestoppter Server verschwindet sofort aus den Targets.

### Monitoring pro Server abschalten

Monitoring ist ein Feature und lässt sich pro Server oder Kategorie abschalten (greift beim nächsten Neustart):

```
/surfcore config set features monitoring false --server lobby01
```

Weitere Einstellungen (Batch-Größe, Puffer, Mindest-Level, Welt-Metriken) stehen im Config-Store-Abschnitt `monitoring`, siehe [Monitoring für Entwickler](../entwickler/monitoring.md).

## Erreichbarkeit und Sicherheit

- **Loki** hat keine eigene Authentifizierung (`auth_enabled: false`, ein Tenant). Stehen die Game-Server nicht auf dem Monitoring-Host, entweder `LOKI_PUBLISH=0.0.0.0:3100` mit einer Firewall, die nur die Game-Server zulässt, oder einen Reverse Proxy mit TLS und Basic Auth nur vor `/loki/api/v1/push`. Die Query-API nie öffentlich machen: Die Logs enthalten Spieler-UUIDs.
- **Metrics-Ports** nur vom Monitoring-Host aus erreichbar machen, nie öffentlich.
- **Prometheus** braucht Zugriff auf den Metrics-Port des Microservice und jedes Servers. Läuft der Microservice in einem anderen Compose-Projekt auf demselben Host, hänge `prometheus` per Compose-Override an dessen Netz, statt den Port zu veröffentlichen.
- **Grafana** nur hinter einem Reverse Proxy mit TLS.

## Logs in Loki

**Stream-Labels:** `network`, `platform` (`paper`, `velocity`, `minestom`, `microservice`), `server`, `category`, `level`.

**Structured Metadata:** `logger`, `thread`, `plugin`, `error_code`, `player` sowie jeder Eintrag des Log4j2-`ThreadContext`.

Alloy liefert die Container-Logs der Infrastruktur mit `stack="surf-core-infra"`, `container`, `compose_service`, `compose_project` und – falls die Zeile eins enthält – `level`.

```logql
{network="surf", server="lobby01", level=~"WARN|ERROR"}
{network="surf"} | error_code="a1b2c3d4"
{stack="surf-core-infra", compose_service="postgres"}
```

## Alerts

Alertmanager schickt alle Alerts an einen Discord-Kanal, gruppiert nach `alertname`, `network` und `server` (eine Nachricht pro Server). `group_wait` 30 s, `group_interval` 5 min, Wiederholung alle 4 h, bei Auflösung eine „RESOLVED“-Nachricht.

### `prometheus/rules/surf-core.yml`

| Alert | Bedingung | Dauer | Severity |
|---|---|---|---|
| `SurfCoreServerDown` | `up{job="surf-core"} == 0` (im Register, aber nicht erreichbar) | 2 min | critical |
| `SurfCoreMicroserviceDown` | `up{job="surf-core-microservice"} == 0` | 1 min | critical |
| `SurfCoreRedisDisconnected` | `surf_core_redis_connected == 0` | 2 min | critical |
| `SurfCoreRabbitMqDisconnected` | `surf_core_rabbitmq_connected == 0` | 2 min | critical |
| `SurfCoreLowTps` | `surf_core_paper_tps{window="1m"} < 15` | 5 min | warning |
| `SurfCoreSlowMinestomTicks` | p95 von `surf_core_minestom_tick_seconds` > 50 ms | 5 min | warning |
| `SurfCoreErrorRateHigh` | mehr als 1 erfasster Fehler pro Sekunde auf einem Server | 5 min | warning |
| `SurfCoreErrorRateSpike` | Fehlerrate (5 min) über dem Fünffachen des Stundenmittels und über 0,1/s | 5 min | warning |
| `SurfCoreRpcFailures` | mehr als 5 % der RPC-Aufrufe eines Servers an einen Service schlagen fehl (bei mehr als 0,1 Aufrufen/s) | 10 min | warning |
| `SurfCoreQueueStuck` | Spieler warten in einer Queue, aber kein erfolgreicher Transfer in 5 min | 5 min | warning |
| `SurfCoreLogLinesDropped` | ein Server hat in 5 min Logzeilen verworfen | sofort | warning |

### `prometheus/rules/monitoring.yml`

| Alert | Bedingung | Dauer | Severity |
|---|---|---|---|
| `MonitoringTargetDown` | ein Dienst des Stacks (`prometheus`, `alertmanager`, `loki`, `grafana`, `alloy`) nicht erreichbar | 5 min | critical |
| `SurfCoreTargetsMissing` | `absent(up{job="surf-core"})`: kein Server-Target vorhanden | 10 min | warning |
| `PrometheusServiceDiscoveryFailing` | Abrufe von `/monitoring/targets` schlagen fehl | 10 min | warning |
| `PrometheusRuleEvaluationFailures` | Regel-Auswertung schlägt fehl | sofort | warning |
| `PrometheusNotificationsFailing` | Prometheus erreicht Alertmanager nicht | sofort | warning |
| `AlertmanagerNotificationsFailing` | Alertmanager kann nicht an Discord liefern | sofort | critical |
| `LokiDiscardingLines` | Loki verwirft Logzeilen (Rate-Limit, zu alt, zu lang) | sofort | warning |

### Unterdrückungen (Inhibit Rules)

- Ist `SurfCoreServerDown` aktiv, werden alle `warning`-Alerts desselben Servers unterdrückt.
- Ist `SurfCoreMicroserviceDown` aktiv, werden `SurfCoreRpcFailures`, `SurfCoreTargetsMissing` und `PrometheusServiceDiscoveryFailing` unterdrückt.
- Ein `critical`-Alert unterdrückt den `warning`-Alert mit gleichem Namen, Netzwerk und Server.

## Konfigurationsdateien

| Pfad | Inhalt |
|---|---|
| `compose.yml`, `.env.example` | Dienste und alle Variablen |
| `prometheus/prometheus.yml` | Scrape-Jobs (Template) |
| `prometheus/rules/surf-core.yml` | Alerts der surf-core-Prozesse |
| `prometheus/rules/monitoring.yml` | Alerts des Stacks selbst |
| `alertmanager/alertmanager.yml` | Discord-Receiver, Gruppierung, Inhibit Rules |
| `loki/loki.yml` | Loki: Retention, Limits, Structured Metadata, Volume-Abfragen |
| `alloy/config.alloy` | welche Container-Ausgaben an Loki gehen, `level`-Erkennung |
| `grafana/provisioning/datasources/datasources.yml` | Datenquellen mit den UIDs `prometheus`, `loki`, `alertmanager` |
| `grafana/provisioning/dashboards/dashboards.yml` | Dashboard-Provider: Ordner „surf-core“, Reload alle 60 s, keine Änderungen über die UI |
| `grafana/dashboards/*.json` | die [Dashboards](dashboards.md) |

{% hint style="info" %}
Für lokale Tests gibt es ein schlankes Overlay ohne Alertmanager und Alloy im [Testnetzwerk](testnetzwerk.md#monitoring).
{% endhint %}
