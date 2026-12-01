---
description: >-
  PromQL- und LogQL-Beispiele für Grafana-Panels über eigene Plugin-Metriken,
  Events und die Metriken von surf-core.
icon: chart-line
---

# Grafana-Abfragen

Beispiele für Panels zu den Metriken und Events aus [Monitoring](../monitoring.md). Sie folgen dem Stil der mitgelieferten Dashboards ([Dashboards](../../betrieb/dashboards.md)): jedes Dashboard hat die Variable `network`, Server-Dashboards zusätzlich `server` (Mehrfachauswahl). Die Datasources haben die UIDs `prometheus` und `loki`.

Das Beispiel-Plugin heißt `surf-homes-paper` (Präfix `surf_homes_`) und nutzt:

```kotlin
private val monitoring = SurfMonitoring.plugin("surf-homes-paper")
private val teleportsOk = monitoring.counter("teleports", "result", "success")
private val teleportsFailed = monitoring.counter("teleports", "result", "failure")
private val teleportTime = monitoring.timer("teleport")
// Event: monitoring.event("homes.teleported", mapOf("result" to …, "reason" to …, "player_uuid" to …))
```

---

## PromQL: eigene Metriken

```promql
# Teleports pro Minute nach Ergebnis, netzwerkweit
sum by (result) (rate(surf_homes_teleports_total{network="$network"}[$__rate_interval])) * 60
```

```promql
# Fehlerquote pro Server
sum by (server) (rate(surf_homes_teleports_total{network="$network", result="failure"}[5m]))
  / sum by (server) (rate(surf_homes_teleports_total{network="$network"}[5m]))
```

```promql
# p95 der Teleport-Dauer
histogram_quantile(0.95, sum by (le) (rate(surf_homes_teleport_seconds_bucket{network="$network"}[$__rate_interval])))
```

```promql
# Durchschnittliche Dauer pro Server
sum by (server) (rate(surf_homes_teleport_seconds_sum{network="$network", server=~"$server"}[$__rate_interval]))
  / sum by (server) (rate(surf_homes_teleport_seconds_count{network="$network", server=~"$server"}[$__rate_interval]))
```

```promql
# Gauge: aktueller Wert pro Server
max by (server) (surf_homes_cached_homes{network="$network", server=~"$server"})
```

Faustregeln: `rate(…[$__rate_interval])` für Zähler, `increase(…)` für Summen pro Intervall, `histogram_quantile(0.95, sum by (le, …) (rate(…_bucket[…])))` für Timer.

## PromQL: surf-core

```promql
# Spieler pro Server (Backends)
sum by (server) (surf_core_players_online{network="$network", platform=~"paper|minestom"})

# TPS über 1 Minute
max by (server) (surf_core_paper_tps{network="$network", server=~"$server", window="1m"})

# Erfasste Fehler deines Plugins
sum by (server, capture) (increase(surf_core_errors_captured_total{network="$network", plugin="surf-homes-paper"}[$__rate_interval]))

# Abgeschaltete Features
max by (server, feature) (surf_core_feature_enabled{network="$network", server=~"$server"}) == 0

# Change-Bus-Nachrichten nach Typ (auf dem Microservice gezählt)
sum by (type) (increase(surf_core_change_events_total{network="$network", platform="microservice"}[$__rate_interval]))

# Config-Reloads nach Feature
sum by (feature) (increase(surf_core_config_reloads_total{network="$network"}[$__rate_interval]))

# Versionen im Netzwerk (Tabelle)
max by (server, platform, category, version) (surf_core_build{network="$network"})
```

---

## LogQL: Events und Logs

Stream-Labels sind `network`, `platform`, `server`, `category`, `level`. Alles andere (`plugin`, `event`, `logger`, `thread`, `error_code`, `player` und die Event-Felder) ist Structured Metadata und wird nach dem Selektor mit `| feld="wert"` gefiltert.

```logql
# Fehlgeschlagene Teleports mit Grund und Spieler
{network="$network"} | event="homes.teleported" | result="failure"
```

```logql
# Fehlschläge pro Grund über die Zeit
sum by (reason) (count_over_time({network="$network"} | event="homes.teleported" | result="failure" [5m]))
```

```logql
# Alle Events eines Spielers
{network="$network"} | event="homes.teleported" | player_uuid="5c63e51b-82b1-4222-af0f-66a4c31e36ad"
```

```logql
# Alles, was das Plugin ab WARN geloggt hat
{network="$network", level=~"WARN|ERROR|FATAL"} | plugin="surf-homes-paper"
```

```logql
# Fehlerzeilen pro Server
sum by (server) (count_over_time({network="$network", level="ERROR"}[5m]))
```

```logql
# Eine Logzeile zu einem Fehlercode (Präfix genügt, ohne Groß-/Kleinschreibung)
{network="$network"} | error_code=~`(?i)ABCD12.*`
```

```logql
# Zeilen zu einem Spieler (von surf-core gesetzte Metadata player)
{network="$network"} | player="5c63e51b-82b1-4222-af0f-66a4c31e36ad"
```

---

## Ein Dashboard mit zwei Panels

Ein eigenes Dashboard legst du in Grafana im Ordner „General“ an. Der Ordner „surf-core“ wird aus Dateien provisioniert und lässt sich in der Oberfläche nicht ändern. Minimales Beispiel:

```json
{
  "uid": "surf-homes",
  "title": "Homes",
  "schemaVersion": 41,
  "templating": { "list": [
    { "name": "network", "type": "query",
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "query": { "query": "label_values(up, network)", "refId": "network" }, "refresh": 1 }
  ] },
  "panels": [
    { "id": 1, "type": "timeseries", "title": "Teleports pro Minute",
      "gridPos": { "x": 0, "y": 0, "w": 12, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [ { "refId": "A", "legendFormat": "{{result}}",
        "expr": "sum by (result) (rate(surf_homes_teleports_total{network=\"$network\"}[$__rate_interval])) * 60" } ] },
    { "id": 2, "type": "logs", "title": "Fehlgeschlagene Teleports",
      "gridPos": { "x": 12, "y": 0, "w": 12, "h": 8 },
      "datasource": { "type": "loki", "uid": "loki" },
      "targets": [ { "refId": "A",
        "expr": "{network=\"$network\"} | event=\"homes.teleported\" | result=\"failure\"" } ] }
  ]
}
```

Wie du ein Dashboard netzwerkweit ins Repository aufnimmst und Alerts ergänzt, steht unter [Dashboards](../../betrieb/dashboards.md).
