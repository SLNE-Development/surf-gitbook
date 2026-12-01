---
description: >-
  Checkliste, um surf-core 3.0 im Netzwerk auszurollen oder auf eine neue Version zu aktualisieren.
icon: rocket
---

# Deployment-Runbook

Dieses Runbook beschreibt, wie du surf-core 3.0 auf Paper, Velocity und Minestom sowie den surf-core-Microservice ausrollst oder aktualisierst. Die Schritte sind als Checkliste nummeriert; arbeite sie der Reihe nach ab.

{% hint style="warning" %}
Server, Proxies und Microservice tauschen Nachrichten über Redis und RabbitMQ aus, die über Klassennamen identifiziert werden. **Alle Prozesse eines Netzwerks müssen dieselbe surf-core-Version haben.** Plane ein Update daher als gemeinsamen Neustart des ganzen Netzwerks, nicht als schrittweises Rolling Update.
{% endhint %}

## Bestandteile

| Komponente | Artefakt | Wohin |
|---|---|---|
| Paper-Plugin | `surf-core-paper-<version>-all.jar` | `plugins/` jedes Paper-Servers |
| Velocity-Plugin | `surf-core-velocity-<version>-all.jar` | `plugins/` jedes Proxys |
| Minestom-Plugin | `surf-core-minestom-<version>-all.jar` | `plugins/` jedes Minestom-Servers |
| Placeholder-Expansion | `surf-core-placeholder-expansion-<version>-all.jar` | Expansions-Ordner von MiniPlaceholders auf **Velocity** (Paper braucht sie nicht, `surf-core-paper` registriert die Expansion selbst) |
| Microservice | `surf-core-microservice-<version>-all.jar` bzw. Docker-Image `ghcr.io/slne-development/surf-core-microservice` | genau eine Instanz pro Netzwerk |
| Launcher (optional) | `surf-core-launcher-server-<version>-all.jar` | Startskript des Servers, siehe [Launcher](#launcher-optional) |

Alle JARs hängen am GitHub-Release der jeweiligen Version.

### Abhängigkeiten pro Plattform

| Plattform | Pflicht-Plugins | Optional |
|---|---|---|
| Paper | surf-api, `surf-redis-paper`, `surf-rabbitmq-paper`, LuckPerms, MiniPlaceholders, `surf-punish-paper` | `surf-transaction-paper`, PolarLoader |
| Velocity | surf-api, `surf-redis-velocity`, `surf-rabbitmq-velocity`, LuckPerms | MiniPlaceholders (für die Placeholder-Expansion) |
| Minestom | `surf-redis-minestom`, `surf-rabbitmq-minestom` | – |

Infrastruktur: eine PostgreSQL-Datenbank (nur der Microservice verbindet sich), Redis und RabbitMQ (alle Prozesse).

## Checkliste

### Vorbereitung

1. **Version festlegen.** Alle Plugins, die Placeholder-Expansion und der Microservice kommen aus demselben Release.
2. **Datenbank sichern.** Der Microservice legt beim Start Schemas und Tabellen an; sichere die Datenbank vor jedem Update, damit du zurückrollen kannst.
3. **Umgebungsvariablen prüfen.** Die vollständige Liste steht in [Umgebungsvariablen](umgebungsvariablen.md). Mindestens:
   - Microservice: `SURF_DATABASE_*`, `SURF_RABBITMQ_*`, `SURF_REDIS_*` und, falls die Schemas nicht den Standardnamen entsprechen, `SURF_CORE_SCHEMA_*`.
   - Alle Server/Proxies: `SURF_RABBITMQ_*` und `SURF_REDIS_*` (bzw. die Konfiguration der surf-rabbitmq-/surf-redis-Plugins).
   - Secrets als Umgebungsvariablen, nie in Konfigurationsdateien: `SURF_CORE_CHAT_OPENAI_API_KEY`, `SURF_CORE_CONTENTCREATOR_TWITCH_CLIENT_ID`/`_SECRET` (Paper/Minestom), `SURF_CORE_CONNECTION_MINECRAFT_AUTH_TOKEN` (Velocity).
4. **Server-Identität prüfen.** Jeder Server und Proxy braucht eine `config.yml` im Plugin-Ordner (`plugins/surf-core-paper/`, `plugins/surf-core-velocity/`, `plugins/surf-core-minestom/`):

   ```yaml
   server-name: lobby01
   server-display-name: Lobby 01
   server-category: lobby
   server-uuid: <uuid>
   standalone: false
   ```

   Paper und Minestom starten nicht, solange `server-name`, `server-display-name` oder `server-category` leer oder `unknown` ist. `server-name` muss dem Servernamen in der `velocity.toml` entsprechen.
5. **Standalone-Server kennzeichnen.** Ein Paper-Server ohne Velocity davor (z. B. ein Bauserver) setzt `standalone: true`. Er registriert joinende Spieler dann selbst; Serverwechsel, Transfers, `/send` und `/hub` antworten mit einer Meldung. Alle Server hinter einem Proxy behalten `standalone: false`, sonst würden Spieler doppelt registriert.
6. **Discord-Bot-Token** für den Microservice in `config/social.properties` eintragen (`discord-bot-token=…`). Die Datei wird beim ersten Start mit einem Platzhalter angelegt; ohne Token loggt der Microservice einen Fehler und die Social-Verknüpfungen können keine Discord-Daten abrufen.

### Netzwerk stoppen

7. **Wartung ankündigen** und alle Proxies, Server und den Microservice stoppen. Weil alle Prozesse dieselbe Version brauchen, läuft während des Updates nichts parallel.
8. **JARs austauschen.** Auf jedem Server und Proxy die surf-core-JAR der neuen Version einlegen, auf Velocity zusätzlich die Placeholder-Expansion. Prüfe, dass pro Server genau **eine** `surf-core-*`-JAR im `plugins/`-Ordner liegt.
9. **Microservice-Image bzw. -JAR** auf die neue Version setzen.

### Microservice zuerst

10. **Microservice starten.** Er muss vor allen Servern laufen: Konfiguration, Übersetzungen, Spielerregister und alle RPC-Dienste der Server liegen dort.
11. **Datenbank-Migration im Log prüfen.** Beim Start legt der Microservice in einer Transaktion fehlende Schemas und Tabellen aller Features an (`surf-core`, `surf-chat`, `surf-clan`, `surf-friends`, `surf-shrieker`, `surf-settings`, `surf-playtime`, `surf-death-messages` bzw. die Werte aus `SURF_CORE_SCHEMA_*`). Ein Fehler hier bricht den Start ab. Schemanamen müssen kleingeschrieben sein und dürfen weder `.` noch `"` enthalten, sonst verweigert der Microservice den Start.
12. **Verbindungen prüfen.** Das Log zeigt die Verbindung zu Redis und RabbitMQ; mit Monitoring liefern `surf_core_redis_connected` und `surf_core_rabbitmq_connected` den Wert `1` (siehe [Dashboards](dashboards.md#microservice-und-rpc)).

### Server und Proxies

13. **Backend-Server starten** (Paper, Minestom). Beim ersten Start legt jeder Server die Standardwerte seiner Features im Config-Store ab. Starte bei unterschiedlichen Kategorien zuerst einen repräsentativen Server pro Kategorie.
14. **Proxies starten** (Velocity).
15. **Feature-Switches setzen**, falls ein Server Features nicht nutzen soll. Ohne Eintrag sind alle schaltbaren Features an. Die Änderung greift beim nächsten Neustart des Servers:

    ```
    /surfcore config set features tab false --category event
    /surfcore config set features monitoring false --server lobby01
    ```

    Details: [Konfiguration](../team/konfiguration.md), [Features](../ueberblick/features.md).

### Prüfschritte

16. **Logs** aller Prozesse auf `ERROR` durchsehen. Jeder Server loggt beim Start `Features on <server>: …` und `Switched off on <server>: …`; ein Feature, dessen Abhängigkeit abgeschaltet ist, startet nicht und wird als Fehler gemeldet.
17. **Konfiguration:** `/surfcore config get <feature>` listet jeden Eintrag mit seinem Scope.
18. **Spieler-Flow:** Mit einem Test-Account (z. B. `Steve`) über den Proxy joinen, `/whereami` und `/hub` ausführen, einen Serverwechsel testen.
19. **Monitoring** (falls eingerichtet, siehe [Monitoring-Stack](monitoring-stack.md)): In Prometheus unter *Status → Targets* steht jeder Server im Job `surf-core` als `UP`, das Dashboard *Network* zeigt Spieler, *Logs and errors* zeigt Zeilen jedes Servers.
20. **Fehlerberichte:** Ist `SURF_CORE_SENTRY_DSN` gesetzt, kommen Fehler in GlitchTip an (siehe [Fehlerberichte](../entwickler/fehlerberichte.md)).
21. **Berechtigungen:** Die Default-Gruppe braucht die Spielerbefehle, Team- und Admin-Gruppen ihre Knoten, siehe [LuckPerms](../berechtigungen/luckperms.md).

### Rollback

22. **Netzwerk stoppen** (alle Prozesse, wie in Schritt 7).
23. **Vorherige Version einspielen:** alte surf-core-JARs auf allen Servern und Proxies, altes Microservice-Image. Nie nur einen Teil des Netzwerks zurückrollen.
24. **Datenbank zurückspielen**, wenn die neue Version beim Start Tabellen angelegt oder Daten geschrieben hat, die die alte Version nicht kennt.
25. **Microservice zuerst starten**, dann Server, dann Proxies – wie beim Ausrollen.

{% hint style="info" %}
Jeder Server hält die zuletzt geladene Konfiguration in `plugins/surf-core-*/cache/` (`config.json`, `translations.json`, `commandcontrol.json`) und startet daraus, wenn der Microservice nicht erreichbar ist. Diese Dateien musst du nicht sichern; kopiere den Cache eines Servers aber nie auf einen anderen.
{% endhint %}

## Launcher (optional)

Der `surf-core-launcher-server` startet den Minecraft-Server als Kindprozess, meldet Start, Online-Status, Absturz und Nichterreichbarkeit über Redis und kann surf-Plugins vor dem Start aus GitHub-Releases aktualisieren.

- Konfiguration: `core-launcher-config.yml` im Arbeitsverzeichnis (`serverStartupCommand`, `startedMessage`, `serverName`, `serverDisplayName`, `serverCategory`, `serverUuid`, `autoUpdateSurfPlugins`, `personalAccessToken`, `autoUpdateIgnoredPlugins`, `logGithubReleaseFetchFailures`).
- Der Launcher braucht den Konfigurationsordner von `plugins/surf-redis-paper` oder `plugins/surf-redis-velocity`.
- Er hängt `-DLAUNCHED_BY_CORE` an den Startbefehl. Die Plugins erkennen daran, dass der Launcher die Start-/Online-Events sendet.
- Pflicht-Umgebungsvariablen: `SERVER_MEMORY`, `SERVER_PORT`; für Plugin-Updates `SURF_GITHUB_TOKEN` (oder `personalAccessToken`). Siehe [Umgebungsvariablen](umgebungsvariablen.md#launcher).

## Weiter

- [Umgebungsvariablen](umgebungsvariablen.md)
- [Monitoring-Stack](monitoring-stack.md) und [Dashboards](dashboards.md)
- [Testnetzwerk](testnetzwerk.md) – das Update vorher lokal durchspielen
- [Architektur](../ueberblick/architektur.md)
