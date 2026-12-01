---
description: >-
  Lokales Docker-Testnetzwerk mit Velocity, Paper, Minestom, Microservice, PostgreSQL, Redis und
  RabbitMQ: Aufbau, Start und optionale Overlays.
icon: flask
---

# Testnetzwerk

Unter [`docker/test-network/`](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/docker/test-network) liegt ein komplettes surf-core-Netzwerk für Docker. Es ist nur für lokale Tests gedacht: Alle Zugangsdaten sind selbst erzeugte Testwerte in einer `.env`.

## Inhalt

| Dienst | Image / Version | Host-Port |
|---|---|---|
| `velocity` | `itzg/mc-proxy`, Velocity 4.3.1 | `PROXY_PORT` (`25565`, alle Interfaces) |
| `paper` | `itzg/minecraft-server`, Paper 26.3 Build 259 | keiner (nur über den Proxy) |
| `minestom` | surf-minestom-lobby 2.1.0 auf `eclipse-temurin:25-jre` | keiner (nur über den Proxy) |
| `microservice` | lokal gebaute `surf-core-microservice`-JAR auf `eclipse-temurin:25-jre` | keiner |
| `postgres` | `postgres:17-alpine`, Datenbanken `surf` und `luckperms` | `127.0.0.1:${POSTGRES_PORT}` |
| `redis` | `redis:7.4-alpine` mit Passwort | `127.0.0.1:${REDIS_PORT}` |
| `rabbitmq` | `rabbitmq:4.1-management-alpine`, Benutzer `surf` | `127.0.0.1:${RABBITMQ_PORT}`, UI `127.0.0.1:${RABBITMQ_MANAGEMENT_PORT}` |
| `luckperms-init` | einmaliger Container, richtet LuckPerms ein und beendet sich | keiner |

- Der Proxy läuft im Online-Mode (echte Accounts, abschaltbar mit `PROXY_ONLINE_MODE=false`) mit Modern Forwarding; Paper und Minestom sind Offline-Mode-Backends.
- Spieler landen auf `lobby` (Minestom); `/server paper` wechselt auf Paper.
- Paper, Velocity und Minestom teilen sich die LuckPerms-Datenbank `luckperms` und synchronisieren Änderungen über Redis.
- Der Microservice läuft mit verkürzten Freundschaftsanfrage-Sperren (`2m`/`1m`/`10m`/`8m` statt `24h`/`30m`/`30d`/`7d`), damit sich die Eskalation in Minuten testen lässt.
- Ein Netzwerk braucht etwa 7 GB Arbeitsspeicher.

## Starten

Voraussetzungen: Docker mit Compose, Bash, `curl`, `unzip` und ein JDK für den Gradle-Build.

```shell
cd docker/test-network
cp .env.example .env    # jedes change-me ersetzen, z. B. mit: openssl rand -hex 16
../../gradlew -p ../.. :surf-core-paper:shadowJar :surf-core-minestom:shadowJar \
    :surf-core-velocity:shadowJar :surf-core-microservice:shadowJar \
    :surf-core-placeholder-expansion:shadowJar
./fetch-plugins.sh      # lädt die gepinnten Fremd-JARs, kopiert die lokalen surf-core-JARs
docker compose up -d
docker compose logs -f paper minestom velocity microservice
```

Anschließend mit einem Minecraft-26.3-Client auf `localhost:25565` verbinden.

### `.env`

| Variable | Bedeutung |
|---|---|
| `POSTGRES_PASSWORD`, `REDIS_PASSWORD`, `RABBITMQ_PASSWORD` | Passwörter der Infrastruktur |
| `VELOCITY_FORWARDING_SECRET` | geteiltes Secret von Velocity, Paper und der Minestom-Lobby |
| `RCON_PASSWORD` | RCON von Paper und Velocity (für `rcon-cli` und `luckperms-init`) |
| `COMPOSE_PROJECT_NAME` | Compose-Projekt, Default `surf-core-test` |
| `PROXY_PORT`, `POSTGRES_PORT`, `REDIS_PORT`, `RABBITMQ_PORT`, `RABBITMQ_MANAGEMENT_PORT` | Host-Ports (außer dem Proxy nur an `127.0.0.1`) |
| `PROXY_ONLINE_MODE` | `true`: Mojang-Authentifizierung; `false`: beliebige Namen, praktisch für mehrere Test-Clients |
| `PAPER_VERSION`, `PAPER_BUILD`, `VELOCITY_VERSION` | gepinnte Server-Versionen |

### `fetch-plugins.sh`

Lädt alle benötigten Fremd-JARs mit festen Versionen nach `plugins/` (surf-api, surf-rabbitmq, surf-redis, surf-punish, LuckPerms, MiniPlaceholders, CommandAPI, packetevents, die Minestom-Lobby) und kopiert die lokal gebauten surf-core-JARs dazu, die Placeholder-Expansion in den MiniPlaceholders-Expansions-Ordner von Velocity. Jede JAR wird mit `unzip -t` geprüft; bei einer defekten bricht das Skript ab.

- Bereits vorhandene Dateien bleiben erhalten; ein erneuter Aufruf aktualisiert nur die surf-core-JARs.
- `./fetch-plugins.sh --clean` löscht `plugins/` und lädt alles neu.
- Versionen lassen sich per Umgebungsvariable überschreiben (`SURF_API_VERSION`, `SURF_RABBITMQ_VERSION`, `SURF_REDIS_VERSION`, `SURF_PUNISH_VERSION`, `LOBBY_VERSION`, `LUCKPERMS_BUILD`, `LUCKPERMS_VERSION`, `MINIPLACEHOLDERS_VERSION`, `COMMANDAPI_VERSION`, `PACKETEVENTS_VERSION`).

### Nach Code-Änderungen

```shell
../../gradlew -p ../.. :surf-core-paper:shadowJar   # bzw. die geänderten Module
./fetch-plugins.sh
docker compose restart paper minestom velocity microservice
```

## Stoppen und zurücksetzen

```shell
docker compose stop     # alle Daten bleiben
docker compose down     # Container weg, Volumes bleiben
docker compose down -v  # alles weg: Datenbanken, Welten, LuckPerms, Bibliotheken
```

## Konsole und Berechtigungen

```shell
docker compose exec paper rcon-cli <command>       # Paper
docker compose exec velocity rcon-cli <command>    # Velocity, LuckPerms heißt dort lpv
docker compose exec minestom console <command>     # Minestom, Ausgabe erscheint im Log
docker compose logs --tail 30 minestom

docker compose exec velocity rcon-cli lpv user Steve permission set surf.core.example true
docker compose exec velocity rcon-cli lpv user Steve info
```

Paper beantwortet RCON asynchron: `lp` wendet Änderungen an, gibt aber nichts aus. Zum Lesen nimm `lpv` auf Velocity oder die Minestom-Konsole. LuckPerms kennt einen Namen erst nach dem ersten Join; davor die UUID verwenden.

Beim ersten Start legt `luckperms-init` (`luckperms/init.sh`) die Gruppe `admin` (Gewicht 100, `*`) an, gibt `default` alle Spielerbefehle (`surf.core.command.*`) und trägt die im Skript unter `ADMINS` bzw. `DEFAULT_ONLY` gelisteten Accounts über ihre Mojang-UUID ein. Das passiert einmal pro Volume; erneut ausführen:

```shell
docker compose run --rm -e FORCE=1 luckperms-init
```

## Konfiguration bearbeiten

Die Plugin-Ordner sind auf den Host gemountet (gitignored), sodass du Konfigurationen ohne Container-Zugriff bearbeiten kannst:

| Host-Ordner | Container-Pfad |
|---|---|
| `data/paper/surf-core-paper/` | `paper:/data/plugins/surf-core-paper` |
| `data/minestom/surf-core-minestom/` | `minestom:/server/plugins/surf-core-minestom` |
| `data/velocity/surf-core-velocity/` | `velocity:/server/plugins/surf-core-velocity` |
| `data/microservice/config/` | `microservice:/app/config` |

Fehlende Ordner legt Docker an; beim nächsten Start werden sie mit den Standardkonfigurationen gefüllt. Der Microservice liest seine Konfiguration nur beim Start (`docker compose restart microservice`). Dort liegt auch `social.properties`; ohne echtes Discord-Bot-Token loggt der Microservice `Discord bot token is not configured!`.

Weitere Dateien:

| Pfad | Inhalt |
|---|---|
| `compose.yml` | Dienste und Umgebungsvariablen für surf-rabbitmq, surf-redis, surf-database und LuckPerms |
| `config/velocity/` | `velocity.toml` und surf-core-Identität des Proxys |
| `config/paper/` | `config/paper-global.yml` (Velocity-Secret) und surf-core-Identität von Paper |
| `minestom/config.yml` | Lobby-Konfiguration (Port, Velocity-Secret, PostgreSQL); Platzhalter füllt `start.sh` |
| `minestom/plugin-config/` | wird bei jedem Start über `plugins/` der Lobby kopiert (surf-core-Identität) |
| `minestom/worlds/lobby.polar` | flache Lobby-Welt, einmalig importiert |
| `postgres/init.sql` | legt Schema `surf-core`, Schema `surf_minestom_lobby` und Datenbank `luckperms` an |
| `luckperms/init.sh` | LuckPerms-Einrichtung |

{% hint style="info" %}
`JAVA_TOOL_OPTIONS` schaltet in jeder JVM die nativen Netty-Transports ab (auch in den relozierten Netty-Kopien von surf-rabbitmq und surf-redis), weil der WSL2-Kernel von Docker Desktop `io_uring` ablehnt.
{% endhint %}

## Optionale Overlays

### Standalone-Paper

`compose.standalone.yml` fügt `paper-standalone` hinzu: einen Paper-Server ohne Proxy mit `standalone: true` (`config/paper-standalone/`), direkt erreichbar im Offline-Mode auf `127.0.0.1:${STANDALONE_PORT:-25567}`. Er nutzt Microservice, Redis, RabbitMQ und PostgreSQL des Netzwerks; Serverwechsel und Transfers antworten, dass der Server ohne Proxy läuft.

```shell
docker compose -f compose.yml -f compose.standalone.yml up -d paper-standalone
```

### Monitoring

`compose.monitoring.yml` fügt Prometheus, Loki und Grafana mit kleinen Speicherlimits hinzu (zusammen etwa 1 GB, kein Alertmanager, kein Alloy) und setzt auf allen surf-core-Diensten `SURF_CORE_LOKI_URL`, `SURF_CORE_METRICS_PORT=9400`, `SURF_CORE_METRICS_TOKEN` (Default `test-token`), `SURF_CORE_NETWORK=surf` und `SURF_CORE_METRICS_ADDRESS` auf den Compose-Dienstnamen.

```shell
docker compose -f compose.yml -f compose.monitoring.yml up -d
# läuft schon ohne Monitoring: surf-core-Dienste mit neuer Umgebung neu erstellen
docker compose -f compose.yml -f compose.monitoring.yml up -d prometheus loki grafana \
    microservice paper minestom velocity
```

| Dienst | Adresse | Bemerkung |
|---|---|---|
| Grafana | `http://localhost:${GRAFANA_PORT:-3000}` | anonymer Viewer; Login `admin` mit `GRAFANA_ADMIN_PASSWORD` (Default `admin`) |
| Prometheus | `http://localhost:${PROMETHEUS_PORT:-9090}` | *Status → Targets* zeigt die über den Microservice gefundenen Server; Alerts unter *Alerts* |
| Loki | `127.0.0.1:${LOKI_PORT:-3100}` | Retention 72 h |

Die Dashboards kommen direkt aus `infra/monitoring/grafana/dashboards/`: JSON bearbeiten, Grafana lädt es innerhalb einer Minute neu. Die Alert-Regeln aus `infra/monitoring/prometheus/rules/` werden ebenfalls ausgewertet. Mehr zum produktiven Stack: [Monitoring-Stack](monitoring-stack.md).

### Fehlerberichte

`compose.error-reporting.yml` startet einen Fake-Sentry-Endpunkt (`error-capture`, Python) und setzt auf Paper `SURF_CORE_SENTRY_DSN` darauf, `SURF_CORE_SENTRY_ENVIRONMENT=test` und `SURF_CORE_SENTRY_RETRY_SECONDS=10`. Empfangene Envelopes landen in `data/error-capture/envelopes.jsonl`.

```shell
../../gradlew -p ../../test/error-dummy-plugin jar
cp ../../test/error-dummy-plugin/build/libs/surf-error-dummy.jar plugins/paper/
docker compose -f compose.yml -f compose.error-reporting.yml up -d paper error-capture
./error-capture/run-test.sh
```

Das Dummy-Plugin aus `test/error-dummy-plugin` kennt surf-core nicht; `/errordummy listener|task|thread <marker>` wirft eine Exception in einem Listener, einem Task oder einem eigenen Thread. `run-test.sh` prüft, dass jedes Event beim Endpunkt ankommt und dem Dummy-Plugin zugeordnet ist, und dass ein Event während eines Ausfalls im Disk-Cache wartet und nach dem Neustart des Endpunkts zugestellt wird. Mit `SURF_CORE_SENTRY_DEBUG=true` erscheinen die Diagnosen des Sentry-SDK im Log.

## Mehrere Netzwerke auf einem Rechner

In der `.env` ein eigenes `COMPOSE_PROJECT_NAME` und verschobene Ports setzen (`PROXY_PORT`, `POSTGRES_PORT`, `REDIS_PORT`, `RABBITMQ_PORT`, `RABBITMQ_MANAGEMENT_PORT`, `STANDALONE_PORT`). Pro Netzwerk etwa 7 GB Arbeitsspeicher einplanen.

## Gradle-Tasks

| Task | Ergebnis |
|---|---|
| `:surf-core-paper:shadowJar` | `runtime/paper/build/libs/surf-core-paper-<version>-all.jar` |
| `:surf-core-velocity:shadowJar` | `runtime/velocity/build/libs/surf-core-velocity-<version>-all.jar` |
| `:surf-core-minestom:shadowJar` | `runtime/minestom/build/libs/surf-core-minestom-<version>-all.jar` |
| `:surf-core-placeholder-expansion:shadowJar` | `runtime/placeholder-expansion/build/libs/surf-core-placeholder-expansion-<version>-all.jar` |
| `:surf-core-microservice:shadowJar` | `runtime/microservice/build/libs/surf-core-microservice-<version>-all.jar` |
| `:surf-core-launcher-server:shadowJar` | Launcher (im Testnetzwerk nicht verwendet) |
| `build -x test` | alle Module ohne Tests |
| `test` | Unit-Tests aller Module |

{% hint style="warning" %}
Parallele Gradle-Builds in dasselbe `build/libs` können abgeschnittene JARs hinterlassen. `fetch-plugins.sh` erkennt das; baue das betroffene Modul dann nach `./gradlew --stop` mit `:<projekt>:clean :<projekt>:shadowJar` neu.
{% endhint %}
