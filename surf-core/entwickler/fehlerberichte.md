---
description: >-
  surf-core erfasst jeden Fehler auf einem Server, ordnet ihn dem verursachenden
  Plugin zu und schickt ihn an GlitchTip oder einen anderen Sentry-kompatiblen Server.
icon: bug
---

# Fehlerberichte

surf-core erfasst jeden Fehler auf einem Server, **von surf-core und von jedem anderen Plugin**, und schickt ihn an [GlitchTip](https://glitchtip.com) (oder einen anderen Server, der das Sentry-Protokoll spricht). GlitchTip speichert, gruppiert, alarmiert und zeigt die Fehler an; surf-core erfasst und reichert nur an. Es gibt keine Fehlertabellen in der Datenbank und keinen Fehler-Befehl im Spiel.

Der Code liegt im Modul `monitoring` (`dev.slne.surf.monitoring.error`) und ist über `surf-core-api-common` Teil der veröffentlichten API.

{% hint style="success" %}
Für die meisten Plugins ist nichts zu tun: Alles, was mit Throwable auf ERROR geloggt wird, und jede unbehandelte Exception in Listenern, Tasks, Threads und mccoroutine-Scopes wird automatisch erfasst und deinem Plugin zugeordnet.
{% endhint %}

---

## Was automatisch erfasst wird

Die Hooks werden so früh wie möglich installiert (Paper: Plugin-Bootstrap, Velocity: Plugin-Konstruktion, Minestom: `onLoad`, Microservice: Konstruktion) und gelten **serverweit**:

| Hook | Erfasst | `capture`-Tag |
|---|---|---|
| Log4j2-Appender am Root-Logger | alles ab ERROR **mit Throwable**: fehlgeschlagene Listener, Scheduler-Tasks, Befehle, mccoroutine-Logs, `logger.error(…, e)` jedes Plugins | `listener`, `task`, `command` (am Logtext erkannt) oder `log` |
| `Thread.setDefaultUncaughtExceptionHandler` (an den vorherigen Handler gekettet) | Threads, die an einer Exception sterben | `uncaught` |
| `MCCoroutineExceptionEvent` (Paper, Velocity) | fehlgeschlagene Coroutines im mccoroutine-Scope jedes Plugins | `coroutine` |
| `ExceptionManager` von Minestom (gekettet) | Minestom-Listener, Tasks, Packet-Handler | `server` |
| `SurfErrorReporter.coroutineHandler(feature)` in surf-cores Scopes | Coroutines von surf-core | `coroutine` |
| suspendierende Befehls-Executor von surf-core | unerwartete Exceptions in surf-core-Befehlen; der Absender bekommt den Code | `command` |
| `registerReportedRpcService` (Microservice) | fehlgeschlagene RPC-Endpunkte | `rpc` |
| Verbindungsfehler von surf-core | siehe [Codes](#codes) | `connection` |

Derselbe Throwable wird nur **einmal** gemeldet, auch wenn er mehrere Hooks durchläuft: Der erste Hook gewinnt, spätere sehen ihn (oder eine seiner Ursachen) als bereits gemeldet. Fehlerstürme werden auf **20 Events pro Fingerprint und Minute** begrenzt; Befehls- und Verbindungsfehler, für die ein Spieler einen Code bekommen hat, werden immer gesendet.

## Zuordnung (Tags)

| Tag | Inhalt |
|---|---|
| `plugin` | das verursachende Plugin: der erste Stack-Frame (tiefste Ursache zuerst), dessen Klasse ein Plugin-Classloader **definiert** hat. Framework-Plugins, die nur fremden Code ausführen (surf-api, CommandAPI, surf-rabbitmq, surf-redis, packetevents), werden nur beschuldigt, wenn kein anderes Plugin auf dem Stack liegt. `unknown`, wenn kein Plugin beteiligt ist. |
| `plugin.entrypoint` | das letzte Plugin auf dem Stack (dessen Listener/Task/Befehl die Aufrufkette gestartet hat) |
| `plugin.reported` | das Plugin, das der Server in seiner Logzeile genannt hat |
| `feature` | surf-core-Feature aus dem Paket (`dev.slne.surf.core.<layer>.<feature>`), wenn surf-core-Code beteiligt ist |
| `capture` | welcher Hook es erfasst hat |
| `server`, `server.category` | surf-core-Servername und Kategorie |
| `platform` | `paper`, `velocity`, `minestom`, `microservice` |
| `thread` | Thread-Name |
| `player.uuid`, `player.name` (+ Sentry-User) | wenn bekannt: Befehlsabsender, gekickter Spieler, ein Spieler unter den Log-Parametern |
| `command`, `event`, `task`, `coroutine`, `rpc.service`, `rpc.method` | Details zum Hook |
| `code` | der Code, den der Spieler gesehen hat |

`release` ist `surf-core@<version>`, `environment` kommt aus `SURF_CORE_SENTRY_ENVIRONMENT` (Standard `production`).

**Gruppierung:** Der Fingerprint ist der Exception-Typ plus die ersten fünf Frames des verursachenden Codes, ohne Zeilennummern und ohne Compiler-Zähler von Lambdas und anonymen Klassen. Ein Rebuild, der Zeilen verschiebt, teilt ein Issue nicht; eine andere Ursache schon.

## Codes

Der Code, den ein Spieler sieht, sind die **ersten acht Zeichen der Event-ID** in Großbuchstaben (`ABCD1234`). Im Team sucht man in GlitchTip mit `code:ABCD1234` (Tag) oder nach dem Präfix der Event-ID (kleingeschrieben). Ohne DSN gibt es den Code trotzdem; er steht dann neben dem Fehler im Server-Log und als `error_code` in Loki (siehe [Monitoring](monitoring.md)).

Wo Spieler einen Code sehen:

- **Unerwartete Exception in einem surf-core-Befehl:** `error.command.internal` („Interner Fehler, Code ABCD1234“, Hover `error.command.internal-hover`) in der Sprache des Absenders.
- **Verbindungsfehler** (der Spieler wird mit dem Code gekickt): Login-Timeout am Proxy, Kick vom Zielserver beim Verbinden, veraltete Session beim Verbinden zum ersten Server; Paper und Minestom konnten den Spielerzustand nicht prüfen.

---

## Aus eigenem Code melden

Meistens genügt es, den Fehler mit Throwable auf ERROR zu loggen. Brauchst du den Code (z. B. um ihn dem Spieler zu zeigen) oder mehr Kontext, rufe `SurfErrorReporter` direkt auf:

```kotlin
import dev.slne.surf.monitoring.error.Capture
import dev.slne.surf.monitoring.error.ErrorDetails
import dev.slne.surf.monitoring.error.ErrorPlayer
import dev.slne.surf.monitoring.error.SurfErrorReporter

try {
    loadHomes(player)
} catch (e: Exception) {
    val code = SurfErrorReporter.report(
        e,
        Capture.COMMAND,
        ErrorDetails(
            plugin = "surf-homes-paper",
            player = ErrorPlayer(player.uniqueId, player.name),
            tags = mapOf("command" to "home"),
        ),
    )
    player.sendMessage(Component.text("Interner Fehler, Code $code"))
}
```

```kotlin
// Ein eigener Coroutine-Scope, dessen Fehler gemeldet und mit Code geloggt werden
val scope = CoroutineScope(SupervisorJob() + Dispatchers.Default + SurfErrorReporter.coroutineHandler())
```

### API

| Funktion | Bedeutung |
|---|---|
| `SurfErrorReporter.report(throwable, capture: Capture, details: ErrorDetails = ErrorDetails()): String` | meldet und gibt den Code zurück. **Wirft nie.** Ein bereits gemeldeter Throwable behält seinen ersten Code. |
| `SurfErrorReporter.reportDetailed(throwable, capture, details): Report` | wie `report`, zusätzlich mit Zuordnung (`attribution`) und `duplicate` |
| `SurfErrorReporter.reportFailure(message, capture, details): String` | meldet einen Fehler ohne eigene Exception (der Stack zeigt auf den Aufrufer) |
| `SurfErrorReporter.coroutineHandler(feature: String? = null): CoroutineExceptionHandler` | meldet Fehler eines Scopes (ohne `CancellationException`) und loggt sie mit Code |
| `SurfErrorReporter.isSending: Boolean` | ob Events an einen Server gesendet werden (DSN gesetzt und SDK gestartet) |

`Capture`: `COMMAND`, `LISTENER`, `TASK`, `COROUTINE`, `RPC`, `CONNECTION`, `LOG`, `SERVER`, `UNCAUGHT`.

`ErrorDetails` (alle Felder optional):

| Feld | Bedeutung |
|---|---|
| `feature: String?` | surf-core-Feature, wenn besser bekannt als aus dem Stack |
| `plugin: String?` | verursachendes Plugin, wenn besser bekannt als aus dem Stack |
| `player: ErrorPlayer?` | `ErrorPlayer(uuid, name)` |
| `message: String?` | lesbare Beschreibung |
| `logger: String?`, `thread: String?` | Logger bzw. Thread, falls nicht der aktuelle |
| `tags: Map<String, String>` | weitere Tags (`command`, `event`, …) |

Jeder erfasste Fehler zählt die Metrik `surf_core_errors_captured_total{plugin, capture}`.

---

## Wohin die Events gehen

| Umgebungsvariable | Bedeutung |
|---|---|
| `SURF_CORE_SENTRY_DSN` | DSN des GlitchTip-Projekts. **Nicht gesetzt: nichts wird gesendet**, Fehler werden nur (mit Code) geloggt. |
| `SURF_CORE_SENTRY_ENVIRONMENT` | `environment` der Events, Standard `production` |
| `SURF_CORE_SENTRY_RETRY_SECONDS` | Intervall für erneute Zustellversuche, Standard `60` |
| `SURF_CORE_SENTRY_DEBUG` | `true` gibt die Diagnose des SDKs auf stdout aus |
| `SURF_CORE_SERVER_NAME` | nur Microservice: sein `server`-Tag, Standard der Hostname |

Diese Werte sind bewusst keine Einträge im [Config-Store](config-store.md): Das Error-Reporting startet vor allem anderen, damit es auch Startfehler von RabbitMQ und Config-Store erfasst. Details zu den Variablen: [Umgebungsvariablen](../betrieb/umgebungsvariablen.md).

**Ausfälle:** Jedes Event landet zuerst in einem Festplatten-Cache (`plugins/surf-core-<platform>/sentry-cache/`, im Microservice `sentry-cache/` in seinem Datenordner) und wird gelöscht, sobald der Server es angenommen hat. Ist GlitchTip nicht erreichbar, bleiben die Events dort und werden im eingestellten Intervall und beim nächsten Start erneut gesendet; höchstens 200 Events werden aufbewahrt. Ein Code, den ein Spieler während eines Ausfalls bekommen hat, taucht später also trotzdem auf.

Das SDK ist das Sentry-Java-SDK, in die surf-core-Jars geshadet und nach `dev.slne.surf.core.libs.sentry` relocated. Es kollidiert also nicht mit dem Sentry eines anderen Plugins.
