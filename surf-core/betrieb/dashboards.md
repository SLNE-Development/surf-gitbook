---
description: >-
  Die mitgelieferten Grafana-Dashboards von surf-core: Zweck, Variablen, Panels und Abfragen.
icon: chart-line
---

# Dashboards

Grafana lädt die Dashboards aus `infra/monitoring/grafana/dashboards/` in den Ordner **surf-core** (siehe [Monitoring-Stack](monitoring-stack.md)). Sie werden als JSON im Repository gepflegt: Änderungen über die Grafana-UI sind gesperrt, Grafana liest die Dateien jede Minute neu ein.

Alle Dashboards haben die Variable **`network`** (`label_values(up, network)`) und verlinken untereinander über das Tag `surf-core`. Datenquellen sind `prometheus` und `loki` (per UID).

| Dashboard | UID | Variablen | Zeitraum / Refresh |
|---|---|---|---|
| [Network](#network) | `surf-core-network` | `network` | 6 h / 30 s |
| [Server](#server) | `surf-core-server` | `network`, `server` | 3 h / 30 s |
| [Proxy](#proxy) | `surf-core-proxy` | `network`, `proxy` | 6 h / 30 s |
| [Queue](#queue) | `surf-core-queue` | `network`, `queue` | 6 h / 30 s |
| [Microservice and RPC](#microservice-und-rpc) | `surf-core-microservice-rpc` | `network` | 3 h / 30 s |
| [Logs and errors](#logs-and-errors) | `surf-core-logs-errors` | `network`, `server`, `error_code`, `player` | 6 h / 1 min |

## Network

Datei `network.json`. Überblick über ein ganzes Netzwerk: Spieler, Joins, Server, Fehler und Zustand des Microservice.

| Panel | Typ | Inhalt |
|---|---|---|
| Players online | Stat | Netzwerk-Gesamtzahl aus den Sessions in Redis (Microservice) |
| Unique players today | Stat | verschiedene Spieler heute |
| Servers up / Servers down | Stat | Server und Proxies im Register, deren Metrics-Endpunkt antwortet bzw. nicht antwortet |
| Microservice | Stat | `up` des Microservice |
| Errors per minute | Stat | erfasste Fehler aller Prozesse |
| Players online by server | Zeitreihe | Paper- und Minestom-Server gestapelt (Proxies ausgelassen, damit niemand doppelt zählt) |
| Network total | Zeitreihe | Gesamtzahl laut Microservice und Summe über die Proxies |
| Joins and quits per minute (proxies) | Zeitreihe | Logins und Quits über die Proxies |
| Join denials by requirement | Zeitreihe | abgelehnte Joins je Join-Requirement |
| Errors per minute by server | Zeitreihe | Fehler je Server |
| RPC calls per second (microservice) | Zeitreihe | bearbeitete Aufrufe nach `outcome` |
| RPC failure ratio (calling side) | Zeitreihe | Anteil fehlgeschlagener Aufrufe je Server/Proxy |
| Servers | Tabelle | jeder Prozess mit Plattform, Kategorie und surf-core-Version |

```promql
max(surf_core_network_players_online{network="$network"})
sum by (server) (surf_core_players_online{network="$network", platform=~"paper|minestom"})
count(up{job="surf-core", network="$network"} == 0) or vector(0)
max by (server, platform, category, version) (surf_core_build{network="$network"})
```

## Server

Datei `server.json`. Spieler, Tick-Performance, Welten, JVM, Fehler und Logs von Paper- und Minestom-Servern.

**Variable `server`** (Mehrfachauswahl, „All“): `label_values(surf_core_players_online{network="$network", platform=~"paper|minestom"}, server)`.

| Panel | Typ | Inhalt |
|---|---|---|
| Players | Zeitreihe | Spieler je Server |
| TPS (Paper, 1m) | Zeitreihe | `surf_core_paper_tps{window="1m"}` |
| MSPT (Paper, last 100 ticks) | Zeitreihe | Durchschnitt und p95 |
| Tick time (Minestom) | Zeitreihe | p95 und Durchschnitt aus `surf_core_minestom_tick_seconds` |
| Chunks loaded per world / Entities per world | Zeitreihe | nur mit `worldMetrics` (Paper) |
| Heap used / max | Zeitreihe | JVM-Heap |
| GC pause time per second | Zeitreihe | Anteil GC-Pausen |
| CPU and threads | Zeitreihe | Prozess-CPU und Live-Threads |
| Errors by plugin | Zeitreihe | erfasste Fehler je Server und Plugin |
| Disabled features | Tabelle | Features, die per Feature-Switch abgeschaltet sind |
| Logs | Logs | alle Logzeilen der gewählten Server |

```promql
max by (server) (surf_core_paper_tps{network="$network", server=~"$server", window="1m"})
histogram_quantile(0.95, sum by (le, server) (rate(surf_core_minestom_tick_seconds_bucket{network="$network", server=~"$server"}[$__rate_interval])))
max by (server, feature) (surf_core_feature_enabled{network="$network", server=~"$server"}) == 0
```

## Proxy

Datei `proxy.json`. Spieler je Backend, Logins, Ablehnungen, Transfers und JVM der Velocity-Proxies.

**Variable `proxy`** (Mehrfachauswahl, „All“): `label_values(surf_core_players_online{network="$network", platform="velocity"}, server)`.

| Panel | Typ | Inhalt |
|---|---|---|
| Players connected | Zeitreihe | verbundene Spieler je Proxy |
| Players per backend | Zeitreihe | `surf_core_proxy_backend_players` je Backend |
| Logins and quits per minute | Zeitreihe | je Proxy |
| Join denials by requirement | Zeitreihe | abgelehnte Joins je Requirement |
| Transfers: queue results and server switches | Zeitreihe | Queue-Transfers nach Ergebnis, Serverwechsel nach Ziel-Backend |
| RPC calls per second by service | Zeitreihe | Aufrufe der Proxies nach Service und `outcome` |
| Heap used / CPU | Zeitreihe | JVM der Proxies |
| Proxy warnings and errors | Logs | `WARN`, `ERROR`, `FATAL` der gewählten Proxies |

```promql
sum by (backend) (surf_core_proxy_backend_players{network="$network", server=~"$proxy"})
sum by (backend) (increase(surf_core_proxy_server_switches_total{network="$network", server=~"$proxy"}[$__rate_interval]))
```

## Queue

Datei `queue.json`. Länge, Wartezeit und Transfers der Server-Queues.

**Variable `queue`** (Mehrfachauswahl, „All“): `label_values(surf_core_queue_length{network="$network"}, queue)`.

| Panel | Typ | Inhalt |
|---|---|---|
| Players waiting | Stat | Summe der wartenden Spieler |
| Successful transfers (1h) / Failed transfers (1h) | Stat | Transfers der letzten Stunde |
| Wait p95 | Stat | 95. Perzentil der Wartezeit (15 min) |
| Queue length | Zeitreihe | Länge je Queue |
| Wait time (p50 / p95) | Zeitreihe | Wartezeit bis zum erfolgreichen Transfer |
| Successful transfers per minute | Zeitreihe | je Queue |
| Transfer results | Zeitreihe | je Queue und `result` (`success`, `failure`, `skipped`) |

```promql
sum(max by (queue) (surf_core_queue_length{network="$network", queue=~"$queue"})) or vector(0)
histogram_quantile(0.95, sum by (le, queue) (rate(surf_core_queue_wait_seconds_bucket{network="$network", queue=~"$queue"}[$__rate_interval])))
```

## Microservice und RPC

Datei `microservice-rpc.json`. RPC-Aufrufe, Latenz und Fehler auf beiden Seiten, Datenbank-Pool, Change-Bus, Redis und RabbitMQ des Microservice.

| Panel | Typ | Inhalt |
|---|---|---|
| Microservice / Redis / RabbitMQ | Stat | `up` und Verbindungsstatus (0/1) |
| Handled calls per second | Stat | bearbeitete RPC-Aufrufe |
| Failed handled calls (5m) | Stat | Fehleranteil der bearbeiteten Aufrufe |
| Uptime | Stat | Laufzeit des Microservice |
| Handled calls per second by service and method | Zeitreihe | Handler-Seite |
| Handler latency p95 by service and method | Zeitreihe | Bearbeitungszeit im Microservice |
| Handler failures per second by service and method | Zeitreihe | nur Werte > 0 |
| Calls per second by calling server (client side) | Zeitreihe | Aufrufe je Server |
| Round-trip p95 by service and method (client side) | Zeitreihe | Latenz aus Sicht der Server (RabbitMQ plus Bearbeitung) |
| Client failures per second by server and service | Zeitreihe | nur Werte > 0 |
| Database pool | Zeitreihe | R2DBC-Pool nach `state` (`acquired`, `idle`, `pending`) und Maximum |
| Change-bus events by type | Zeitreihe | Events des Change-Bus im Microservice |
| Config and translation reloads | Zeitreihe | Reloads je Feature und der Übersetzungen |
| Microservice heap / CPU and GC | Zeitreihe | JVM des Microservice |

```promql
histogram_quantile(0.95, sum by (le, service, method) (rate(surf_core_rpc_server_seconds_bucket{network="$network"}[$__rate_interval])))
histogram_quantile(0.95, sum by (le, service, method) (rate(surf_core_rpc_client_seconds_bucket{network="$network"}[$__rate_interval])))
sum by (state) (surf_core_db_pool_connections{network="$network"})
```

## Logs and errors

Datei `logs-errors.json`. Log-Volumen, Fehlerzeilen mit Plugin und Fehlercode, Suche nach Fehlercode oder Spieler-UUID, erfasste Fehler und Log-Übertragung.

**Variablen:**

| Variable | Typ | Inhalt |
|---|---|---|
| `server` | Abfrage, Mehrfachauswahl | `label_values(surf_core_players_online{network="$network", platform=~"paper|minestom"}, server)` |
| `error_code` | Textfeld | Fehlercode (Präfix reicht, Groß-/Kleinschreibung egal) |
| `player` | Textfeld | Spieler-UUID (Präfix reicht) |

| Panel | Typ | Inhalt |
|---|---|---|
| Log lines per minute by level | Zeitreihe | alle surf-core-Prozesse (der Server-Filter gilt hier nicht) |
| Log lines per minute by server | Zeitreihe | Volumen je Server |
| Error lines | Tabelle | `ERROR`/`FATAL` der gewählten Server mit `plugin` und `error_code` |
| Search by error code and player uuid | Logs | Suche über alle Prozesse mit `error_code` und/oder `player` |
| Errors captured by plugin / by hook | Zeitreihe | `surf_core_errors_captured_total` nach `plugin` bzw. `capture` |
| Log shipping | Zeitreihe | übertragene und verworfene Zeilen, fehlgeschlagene Pushes je Server |
| Log buffer per server | Zeitreihe | wartende Zeilen im Speicherpuffer (Limit: `lokiBufferSize`) |

```logql
{network="$network", server=~"$server", level=~"ERROR|FATAL"}
{network="$network"} | error_code=~`(?i)${error_code:regex}.*` | player=~`(?i)${player:regex}.*`
sum by (level) (count_over_time({network="$network"}[1m]))
```

{% hint style="success" %}
**Fehlerbericht eines Spielers finden:** Den Code, den der Spieler im Chat bekommen hat, in das Feld *Error code* eintragen. Das Panel *Search by error code and player uuid* zeigt die Logzeile mit Stacktrace.
{% endhint %}

## Eigene Panels

Neue Panels fügst du in der passenden JSON-Datei hinzu (nächste freie `id`, `gridPos` unter den bestehenden Panels, Datenquelle per UID, Filter `network="$network"`) und prüfst sie im [Testnetzwerk](testnetzwerk.md#monitoring). Wie du dafür eigene Metriken anlegst, steht unter [Monitoring für Entwickler](../entwickler/monitoring.md).
