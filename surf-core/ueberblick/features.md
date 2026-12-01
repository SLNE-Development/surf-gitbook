---
description: >-
  Alle Features von surf-core, auf welcher Plattform sie laufen und wie du sie pro Server abschaltest.
icon: puzzle-piece
---

# Features

Jedes Plattform-Plugin besteht aus Features. Ein Feature hat einen festen Namen (z. B. `chat`), unter dem es abgeschaltet, konfiguriert (`/surfcore config … <feature>`) und im Admin-Befehl (`/surfcore <feature> …`) angesprochen wird. Die Features laden in der Reihenfolge der Tabelle; beim Herunterfahren in umgekehrter Reihenfolge.

## Plattform-Matrix

✅ = läuft auf dieser Plattform, – = gibt es dort nicht.

| Feature | Paper | Velocity | Minestom | Abschaltbar |
| --- | :-: | :-: | :-: | :-: |
| `core` | ✅ | ✅ | ✅ | nein |
| `config` | ✅ | ✅ | ✅ | nein |
| `i18n` | ✅ | ✅ | ✅ | ja |
| `join` | ✅ | ✅ | ✅ | ja |
| `settings` | ✅ | ✅ | ✅ | ja |
| `playtime` | ✅ | – | ✅ | ja |
| `vanish` | ✅ | – | – | ja |
| `chat` | ✅ | – | ✅ | ja |
| `friends` | ✅ | ✅ | ✅ | ja |
| `clan` | ✅ | ✅ | ✅ | ja |
| `contentcreator` | ✅ | – | ✅ | ja |
| `nametag` | ✅ | – | ✅ | ja |
| `tab` | ✅ | – | ✅ | ja |
| `profile` | ✅ | – | ✅ | ja |
| `minimap` | ✅ | – | ✅ | ja |
| `queue` | ✅ | ✅ | ✅ | ja |
| `essentials` | ✅ | – | ✅ | ja |
| `commandcontrol` | ✅ | – | – | ja |
| `bitmap` | ✅ | – | ✅ | ja |
| `discord-link` | ✅ | – | – | ja |
| `deathmessages` | ✅ | – | – | ja |
| `connection` | – | ✅ | – | ja |
| `maintenance` | – | ✅ | – | ja |
| `premium` | – | ✅ | – | ja |
| `monitoring` | ✅ | ✅ | ✅ | ja |

Auf Velocity laufen die Features in der Reihenfolge `core`, `config`, `i18n`, `join`, `settings`, `clan`, `friends`, `connection`, `queue`, `maintenance`, `premium`, `monitoring`.

Alle abschaltbaren Features sind standardmäßig **an**.

## Die Features

| Feature | Was es tut | Mehr dazu |
| --- | --- | --- |
| `core` | Server- und Proxy-Register, Netzwerk-Sitzungen der Spieler, Transfers, `/hub`, `/whereami`, Netzwerk-Befehle unter `/surfcore network`, `/surfcore core` bzw. `/surfcorevelocity core` | [Spieler](../spieler/README.md), [Team](../team/README.md), [SurfCoreApi](../entwickler/surf-core-api.md), [SurfPlayer](../entwickler/surf-player.md) |
| `config` | Config-Store: `/surfcore config get\|set\|reset\|export\|import` | [Konfiguration](../team/konfiguration.md), [Config-Store](../entwickler/config-store.md) |
| `i18n` | Übersetzungen aller Features; lädt vor den übrigen Features und folgt dem Änderungskanal; `/surfcore i18n reload\|set` | [Übersetzungen (Team)](../team/uebersetzungen.md), [Übersetzungen (Entwickler)](../entwickler/uebersetzungen.md) |
| `join` | Join-Requirements (Zugangsprüfungen). Eingebaut: `whitelist` und `max-players` auf Paper, `max-players` auf Minestom. Auf Velocity prüft es beim Login und bei jedem Serverwechsel die Requirements des Proxys und des Zielservers | [Zugang](../team/zugang.md), [Join-Requirements](../entwickler/join-requirements.md) |
| `settings` | Spielereinstellungen, die andere Features lesen | [Settings-API](../entwickler/features/settings/README.md) |
| `playtime` | Spielzeit-Erfassung | [Feature-APIs](../entwickler/feature-apis.md) |
| `vanish` | Unsichtbarkeit für Teammitglieder; Spielerargumente und Spielerlisten blenden versteckte Spieler aus | [Team](../team/README.md) |
| `chat` | Chat, Privatnachrichten, Ignorieren, Teamchat | [surf-chat](../../surf-chat/README.md), [Spieler](../spieler/README.md) |
| `friends` | Freundesliste; auf Velocity meldet es Netzwerk-Joins und -Quits an alle Server | [Spieler](../spieler/README.md), [Feature-APIs](../entwickler/feature-apis.md) |
| `clan` | Clans; auf Velocity stellt es die Clan-Nachrichten aller Server zu | [Spieler](../spieler/README.md), [Feature-APIs](../entwickler/feature-apis.md) |
| `contentcreator` | Content-Creator und ihr Twitch-Live-Status (`isLive`, Live-Tag) | [Feature-APIs](../entwickler/feature-apis.md) |
| `nametag` | Nametags über den Spielern, mit Clan- und Content-Creator-Anzeige | [Nametag-API](../entwickler/features/nametag.md) |
| `tab` | Tab-Liste; setzt auch den Anzeigenamen der Spieler (mit LuckPerms-Präfix) | [Feature-APIs](../entwickler/feature-apis.md) |
| `profile` | Profilmenü der Spieler | [Spieler](../spieler/README.md) |
| `minimap` | Regeln für Minimap-Mods (Xaero, JourneyMap, VoxelMap), pro Server einstellbar | [Konfiguration](../team/konfiguration.md) |
| `queue` | Warteschlange für volle Server; auf Velocity zeigt es die Position an und hält Spieler bei kurzen Verbindungsabbrüchen in der Schlange | [Spieler](../spieler/README.md) |
| `essentials` | Allgemeine Spieler- und Teambefehle (inkl. Befehle mit Vanilla-Namen); auf Minestom nur die Befehle, die ohne Vanilla-Weltmechanik sinnvoll sind. Auf Paper zusätzlich der Join-Requirement `restart` | [Spieler](../spieler/README.md), [Team](../team/README.md) |
| `commandcontrol` | Spieler sehen und nutzen nur die Befehle der Commandcontrol-Gruppen, die ihre Permissions erlauben; Gruppen und Allow-Lists liegen in der Datenbank | [Commandcontrol](../team/commandcontrol.md) |
| `bitmap` | `/surfcore bitmap translate\|head`; die Bitmap-API liegt in `surf-core-api-common` | [Team](../team/README.md) |
| `discord-link` | Join-Requirement: Spieler brauchen einen verknüpften Discord-Account und die Mitgliedschaft auf dem Discord-Server. Das Requirement ist aus, bis es pro Server mit `/surfcore discord-link enable` eingeschaltet wird | [Zugang](../team/zugang.md) |
| `deathmessages` | Todesnachrichten; die Tode speichert der Microservice | [Spieler](../spieler/README.md), [Team](../team/README.md) |
| `connection` | Verknüpfung von Discord- und Twitch-Accounts (`/link`, `/unlink`) | [Spieler](../spieler/README.md) |
| `maintenance` | Wartung global und pro Server, mit Countdown, MOTD und Versionstext; der Zugang läuft über den Join-Requirement `maintenance` | [Zugang](../team/zugang.md) |
| `premium` | `/premium` und die Kaufbenachrichtigung aus Tebex; Shop-Link und Gruppennamen im Config-Store | [Spieler](../spieler/README.md) |
| `monitoring` | Logs nach Loki und Metriken unter `/metrics` | [Monitoring (Entwickler)](../entwickler/monitoring.md), [Monitoring-Stack](../betrieb/monitoring-stack.md) |

Alle Befehle mit Argumenten und Permissions: [Spieler](../spieler/README.md), [Team](../team/README.md), [Berechtigungen](../berechtigungen/README.md).

## Feature-Switches

Mit Feature-Switches schaltest du einzelne Features pro Server, pro Kategorie oder netzwerkweit ab.

### Wo die Switches liegen

Die Switches liegen im [Config-Store](../team/konfiguration.md) unter dem Pseudo-Feature **`features`**:

* **Schlüssel**: der Feature-Name (z. B. `tab`)
* **Wert**: `true` oder `false` (als Boolean, nicht als Text)
* **Scope**: `global`, `category:<kategorie>` oder `server:<servername>`. Der spezifischste Scope gewinnt: Server vor Kategorie vor global.

Servername und Kategorie kommen aus der `config.yml` im Plugin-Ordner (`server-name`, `server-category`). Es gibt keine Umgebungsvariable und keine eigene Datei für die Switches.

### Feature abschalten

{% tabs %}
{% tab title="Paper / Minestom" %}
```shell
# auf einem Server
/surfcore config set features tab false --server lobby01
# auf allen Servern einer Kategorie
/surfcore config set features tab false --category event
# Switch für einen Server wieder entfernen
/surfcore config reset features tab --server lobby01
```
{% endtab %}

{% tab title="Velocity" %}
```shell
/surfcorevelocity config set features premium false --server proxy01
```
{% endtab %}
{% endtabs %}

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore config set features` | `<feature> <true\|false> [--server <s>\|--category <c>\|--global]` | `surf.core.admin.config.set` | setzt einen Switch; ohne Scope-Flag gilt `global` |
| `/surfcore config reset features` | `<feature> [--server <s>\|--category <c>\|--global]` | `surf.core.admin.config.reset` | entfernt den Switch in diesem Scope |
| `/surfcore config get features` | `[feature]` | `surf.core.admin.config.get` | zeigt den wirksamen Wert auf diesem Server und alle Einträge |

Auf Velocity heißt der Befehl `/surfcorevelocity config …`, mit denselben Permissions. Andere Werte als `true`/`false` lehnt der Befehl ab („Feature-Schalter sind true oder false.“).

{% hint style="warning" %}
Switches wirken erst beim **nächsten Neustart** des Servers. Eine Änderung loggt der Server nur („they take effect on the next restart“).
{% endhint %}

`core` und `config` lassen sich nicht abschalten; ein Switch für sie wird ignoriert.

### Was beim Start passiert

1. Der Server lädt die Switches mit allen anderen Config-Einträgen vom Microservice. Ist der Microservice nicht erreichbar, nimmt er die zuletzt gespeicherte Kopie `cache/config.json` im Plugin-Ordner.
2. Fehlt ein Switch, gilt der Standard (`true`). Die Standards schreibt der Server beim Start in den Config-Store.
3. Abhängigkeiten werden geprüft (siehe unten).
4. Er loggt das Ergebnis:
   ```
   Features on lobby01: core, config, i18n, …
   Switched off on lobby01: tab
   ```

Der Microservice ist davon nicht betroffen: Er hostet immer alle seine Module.

### Was ein abgeschaltetes Feature bedeutet

* **Nichts wird geladen**: `onLoad`, `onEnable` und die Join-/Quit-Hooks des Features laufen nicht. Damit registriert es keine Befehle, Listener, Tasks oder Config-Dateien. Seine Befehle gibt es auf diesem Server also nicht.
* **Admin-Befehl**: `/surfcore` bzw. `/surfcorevelocity` enthält nur die Unterbefehle der Features, die auf diesem Server laufen.
* **API wirft**: Jeder Aufruf der API des Features wirft eine `FeatureDisabledException` mit der Meldung `<feature> is disabled on <server>` (z. B. `tab is disabled on lobby01`). Das gilt für `SurfChatApi`, `SurfClanApi`, `SurfConnectionApi`, `SurfContentCreatorApi`, `SurfFriendsApi`, `SurfMinimapApi`, `SurfNametagApi`, `SurfPlaytimeApi`, `SurfProfileApi`, `SurfQueueApi`, `SurfSettingsApi`, `SurfTabApi`, `SurfVanishApi` sowie `JoinRequirements.register` und `JoinRequirements.check` (Feature `join`).
* **Monitoring**: Die Metrik `surf_core_feature_enabled{feature="<name>"}` steht auf `0` (an: `1`). Ist `monitoring` selbst aus, stoppt der Server den Metrik-Endpunkt und das Senden der Logs an Loki.

Plugins mit optionaler Abhängigkeit prüfen vorher:

```kotlin
import dev.slne.surf.core.api.feature.SurfFeatures

if (SurfFeatures.isEnabled("tab")) {
    // SurfTabApi nutzen
}
```

`SurfFeatures.isEnabled` ist `true` für Features, die auf dem Server laufen, und auch für Features, die diese Plattform gar nicht hat. `SurfFeatures.enabledFeatures()` und `SurfFeatures.disabledFeatures()` liefern die Listen dieses Servers. Mehr zur API: [Feature-APIs](../entwickler/feature-apis.md).

### Abhängigkeiten

Manche Features brauchen ein anderes Feature auf demselben Server. Ist eine Abhängigkeit aus, **startet das Feature nicht** und gilt als abgeschaltet (inklusive `FeatureDisabledException`). Das setzt sich fort: Features, die ein solches Feature brauchen, starten ebenfalls nicht.

| Feature | braucht |
| --- | --- |
| `chat` | `settings` |
| `friends` | `settings`, `chat` |
| `clan` | `settings`, `chat` |
| `nametag` | `settings`, `clan`, `contentcreator` |
| `tab` | `clan`, `contentcreator`, `playtime` |
| `profile` | `settings`, `friends`, `playtime` |
| `minimap` | `clan`, `friends` |
| `maintenance` | `join` |
| `discord-link` | `join` |

Abhängigkeiten zählen nur, wenn die Plattform das benötigte Feature überhaupt hat. Auf Velocity gibt es z. B. kein `chat`, daher läuft `friends` dort auch ohne.

Der Server loggt für jedes Feature, das deshalb nicht startet, einen Fehler mit Lösung:

```
Feature 'nametag' does not start on lobby01: it needs 'clan', which is switched off. Switch 'clan' on or 'nametag' off (/surfcore config set features nametag false --server lobby01).
```
