---
description: >-
  Mit der Monitoring-API schreibt dein Plugin eigene Metriken nach Prometheus und
  eigene Events nach Loki, ohne Konfiguration.
icon: gauge
---

# Monitoring

surf-core schickt die Logs jedes Prozesses an **Loki**, stellt Metriken für **Prometheus** bereit und bringt **Grafana**-Dashboards mit. Jedes Plugin auf einem surf-core-Server kann sich daran anhängen: eigene Zahlen landen in Prometheus, eigene Events in Loki, und daraus baust du Grafana-Panels.

- Aufbau, Betrieb und Variablen des Stacks: [Monitoring-Stack](../betrieb/monitoring-stack.md)
- Die mitgelieferten Dashboards: [Dashboards](../betrieb/dashboards.md)
- Beispiel-Abfragen für eigene Panels: [Grafana-Abfragen](monitoring/grafana-abfragen.md)

---

## Einbinden

Die API liegt im Paket `dev.slne.surf.monitoring.api` und kommt mit `surf-core-api-common` mit. Mehr ist nicht nötig: Der Server stellt den Rest bereit.

{% hint style="info" %}
Die API **wirft nie**, auch nicht, wenn Monitoring auf dem Server abgeschaltet (Feature `monitoring`) oder nicht konfiguriert ist. Die Aufrufe tun dann einfach nichts. Du musst also nicht vorher prüfen.
{% endhint %}

## Ein Handle pro Plugin

```kotlin
import dev.slne.surf.monitoring.api.SurfMonitoring

private val monitoring = SurfMonitoring.plugin("surf-homes-paper")
```

| Funktion | Bedeutung |
|---|---|
| `SurfMonitoring.plugin(plugin: String): PluginMonitoring` | Handle für ein Plugin (Name, wie der Server ihn kennt). Einmal holen und behalten. |
| `SurfMonitoring.caller(): PluginMonitoring` | Handle des aufrufenden Plugins, über dessen Classloader ermittelt; in heißen Pfaden lieber `plugin(…)` |
| `SurfMonitoring.counter/timer/gauge/event(…)` | Abkürzungen über `caller()` |

Alle Funktionen von `SurfMonitoring` sind `@JvmStatic`, Java-Plugins rufen sie genauso auf:

```java
SurfMonitoring.plugin("surf-homes-paper").counter("teleports", "result", "success").increment();
```

---

## Metriken

```kotlin
// einmal anlegen, z. B. in einem Top-Level-Objekt
private val teleportsOk = monitoring.counter("teleports", "result", "success")
private val teleportsFailed = monitoring.counter("teleports", "result", "failure")
private val teleportTime = monitoring.timer("teleport")

init {
    monitoring.gauge("cached_homes") { HomeCache.size }
}

suspend fun teleport(player: Player, home: Home) {
    val ok = teleportTime.time { doTeleport(player, home) }
    (if (ok) teleportsOk else teleportsFailed).increment()
}
```

### API von `PluginMonitoring`

| Funktion | Prometheus-Name | Bedeutung |
|---|---|---|
| `counter(name: String, vararg tags: String): SurfCounter` | `surf_<slug>_<name>_total` | Zähler |
| `timer(name: String, vararg tags: String): SurfTimer` | `surf_<slug>_<name>_seconds_count`, `_sum`, `_max`, `_bucket` | Dauer in Sekunden mit festen Buckets 1, 5, 10, 25, 50, 100, 250, 500 ms, 1; 2,5; 5; 10 s |
| `gauge(name: String, value: Supplier<Number?>, vararg tags: String)` | `surf_<slug>_<name>` | Wert, der bei jedem Scrape gelesen wird (`null` = kein Wert) |
| `gauge(name: String, vararg tags: String, value: () -> Number?)` | wie oben | Kotlin-Variante |
| `event(name: String, fields: Map<String, Any?> = emptyMap())` | – (Loki) | siehe [Events](#events) |
| `plugin`, `slug` | – | Pluginname und Metrik-Präfix |

| Typ | Funktionen |
|---|---|
| `SurfCounter` | `increment()`, `increment(amount: Double)` |
| `SurfTimer` | `record(amount: Long, unit: TimeUnit)`, `record(duration: java.time.Duration)`, Extension `time { … }` (misst auch, wenn der Block wirft, und gibt sein Ergebnis zurück; Import `dev.slne.surf.monitoring.api.time`) |

**Tags** übergibst du als Paare `key, value, key, value, …`. Ein überzähliger letzter Wert wird ignoriert.

### Namen und Labels

| Regel | Wirkung |
|---|---|
| Präfix (`slug`) | Pluginname kleingeschrieben, alles außer `a-z0-9` wird `_`, ohne führendes `surf_` und ohne Plattform-Suffix (`_paper`, `_velocity`, `_minestom`, `_bukkit`, `_spigot`): `surf-homes-paper` → `homes` → `surf_homes_…` |
| Metrikname | kleingeschrieben, alles außer `a-z0-9_.` wird `_`; Punkte werden in Prometheus zu `_` (`teleport.queue` → `surf_homes_teleport_queue`) |
| Einheiten | Zähler bekommen `_total`, Timer `_seconds` automatisch; hänge sie nicht selbst an |
| Labels jeder Serie | `network`, `platform`, `server`, `category` (vom Server) und `plugin` (dein Pluginname) |
| reservierte Tag-Namen | `plugin`, `network`, `platform`, `server`, `category` werden aus deinen Tags verworfen |
| Tag-Namen | Punkte werden zu `_` |
| Obergrenze | höchstens **500** verschiedene Meter (Name + Tag-Werte) pro Plugin; weitere werden mit einer einzigen Warnung ignoriert |

{% hint style="warning" %}
**Kardinalität niedrig halten.** Tag-Werte kommen aus einer kleinen, festen Menge: Ergebnisse, Feature-, Welt-, Service-Namen. Nie Spieler-UUIDs oder -Namen, Freitext, Fehlercodes oder Zeitstempel: Jeder neue Wert ist eine neue Zeitreihe auf jedem Server. Solche Werte gehören in ein [Event](#events).
{% endhint %}

Die Metriken erscheinen im `/metrics`-Endpunkt des Servers, sofern dort `SURF_CORE_METRICS_PORT` und `SURF_CORE_METRICS_TOKEN` gesetzt sind (siehe [Monitoring-Stack](../betrieb/monitoring-stack.md)). Prometheus findet jeden Server automatisch über den Microservice.

---

## Events

Ein Event ist eine INFO-Logzeile in Loki:

```kotlin
monitoring.event(
    "homes.teleported",
    mapOf("result" to "failure", "reason" to "world-unloaded", "player_uuid" to player.uniqueId),
)
```

ergibt die Zeile `homes.teleported result=failure reason=world-unloaded player_uuid=…` mit

- den Stream-Labels des Servers (`network`, `platform`, `server`, `category`, `level="INFO"`),
- den Structured-Metadata-Feldern `plugin`, `event` (der Event-Name), `logger` (Pluginname), `thread` und **jedem Feld** des Events.

| Regel | Wirkung |
|---|---|
| Feldnamen | in der Metadata nur `[a-zA-Z0-9_]`: `fingerprint.result` wird `fingerprint_result` |
| reservierte Namen | `logger`, `thread`, `plugin`, `error_code`, `player` können nicht überschrieben werden; ein Event-Feld mit diesem Namen fehlt in der Metadata (steht aber in der Zeile). Nimm z. B. `player_uuid`. |
| Anzahl | höchstens 32 Felder; Werte werden nach 1024 Zeichen abgeschnitten |
| `null`-Werte | werden weggelassen |
| Werte | `toString()`; Werte mit Leerzeichen, `"` oder `=` werden in Anführungszeichen gesetzt |
| Level-Filter | Events werden unabhängig von `lokiMinimumLevel` verschickt |

Hohe Kardinalität (UUIDs, Gründe, IDs) ist in Events richtig aufgehoben: Loki indiziert Metadata nicht als Labels.

## Eigene Logzeilen

Was dein Plugin normal loggt, landet ohnehin in Loki und trägt `plugin` als Metadata (Paper und Velocity benennen den Logger jedes Plugins nach dem Plugin; ein Logger mit Klassennamen gehört dem Plugin, dessen Classloader die Klasse definiert hat). Zeilen mit Throwable tragen zusätzlich `error_code`, siehe [Fehlerberichte](fehlerberichte.md).

Einträge im Log4j2-`ThreadContext` (MDC) werden zu Metadata, ganz ohne API:

```java
try (var ignored = CloseableThreadContext.put("homes.result", "failure")) {
    getSLF4JLogger().warn("Teleport of {} failed", player.getName());
}
```

In Loki ist das Feld dann `homes_result`.

---

## Feature-Attribution

| Woher | Zuordnung |
|---|---|
| deine Metriken | Label `plugin` = Name aus `SurfMonitoring.plugin(…)` |
| deine Events | Metadata `plugin` = derselbe Name |
| deine Logzeilen | Metadata `plugin` aus dem Logger-Namen bzw. aus dem verursachenden Plugin bei Fehlern |
| erfasste Fehler | `surf_core_errors_captured_total{plugin, capture}` |
| surf-core selbst | zusätzlich `feature` aus dem Paket `dev.slne.surf.core.<layer>.<feature>` (Fehler) bzw. Labels wie `feature`, `type`, `queue` an den surf-core-Metriken |

## Wichtige surf-core-Metriken

Für eigene Panels nützlich (alle mit `network`, `platform`, `server`, `category`):

| Metrik | Typ | Labels | Bedeutung |
|---|---|---|---|
| `surf_core_build` | Gauge (1) | `version` | surf-core-Version des Prozesses |
| `surf_core_players_online` | Gauge | | Spieler auf dem Server (Proxy: über ihn verbunden) |
| `surf_core_player_joins_total`, `surf_core_player_quits_total` | Counter | | Joins und Quits |
| `surf_core_join_denials_total` | Counter | `requirement` | abgewiesene Joins je Join-Requirement |
| `surf_core_network_players_online` | Gauge | | Netzwerk gesamt (Microservice) |
| `surf_core_paper_tps` | Gauge | `window` (`1m`, `5m`, `15m`) | TPS (Paper) |
| `surf_core_paper_mspt` | Gauge | `stat` (`avg`, `p95`, `max`) | Millisekunden pro Tick (Paper) |
| `surf_core_rpc_client_seconds` | Timer | `service`, `method`, `outcome` | RPC-Aufrufe zum Microservice |
| `surf_core_change_events_total` | Counter | `type` | Nachrichten auf dem [Change-Bus](change-events.md) |
| `surf_core_config_reloads_total` | Counter | `feature` | Config-Reloads ([Config-Store](config-store.md)) |
| `surf_core_translation_reloads_total` | Counter | | Übersetzungs-Reloads |
| `surf_core_feature_enabled` | Gauge 0/1 | `feature` | Zustand der Feature-Switches |
| `surf_core_errors_captured_total` | Counter | `plugin`, `capture` | erfasste Fehler |
| `surf_core_log_lines_shipped_total`, `surf_core_log_lines_dropped_total` | Counter | | verschickte / verworfene Logzeilen |
| `jvm_memory_used_bytes`, `process_cpu_usage`, … | | | JVM-Metriken von Micrometer |

Die vollständige Liste steht unter [Dashboards](../betrieb/dashboards.md).
