---
description: >-
  surf-core 3.0 ist die zentrale Plattform des Surf-Netzwerks: Spielerverwaltung,
  soziale Features, Essentials, Zugangskontrolle und Monitoring in einem Plugin
  pro Plattform plus Microservice.
icon: comet
---

# Willkommen bei surf-core

surf-core besteht aus einem Plugin pro Plattform (Paper, Velocity, Minestom), einem Microservice und einer gemeinsamen, plattformunabhängigen API. Es bringt netzwerkweite Spielerverwaltung, Chat, Freunde, Clans, Tab-Liste, Nametags, Einstellungen, Profile, Vanish, Playtime, Queue, Essentials, Wartung, Whitelist, Join-Requirements, Commandcontrol, Todesnachrichten und Monitoring mit.

{% hint style="info" %}
Die Quelle der Wahrheit ist der Code im Repository [SLNE-Development/surf-player](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core) (Branch `feat/surf-core`). Wenn diese Seiten und der Code sich widersprechen, gilt der Code.
{% endhint %}

## Für wen ist was?

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td>🧭 <strong>Überblick</strong></td><td>Architektur, Plattformen, Microservice, Redis/RabbitMQ, Standalone-Modus und Feature-Schalter</td><td><a href="ueberblick/architektur.md">architektur.md</a></td></tr><tr><td>🎮 <strong>Für Spieler</strong></td><td>Alle Spielerbefehle pro Feature mit Argumenten und Permissions</td><td><a href="spieler/README.md">README.md</a></td></tr><tr><td>🛡️ <strong>Für Team und Admins</strong></td><td><code>/surfcore</code> und <code>/surfcorevelocity</code>, Konfiguration, Übersetzungen, Commandcontrol, Wartung und Whitelist</td><td><a href="team/README.md">README.md</a></td></tr><tr><td>🔑 <strong>Berechtigungen</strong></td><td>Vollständige Permission-Referenz und LuckPerms-Gruppen</td><td><a href="berechtigungen/README.md">README.md</a></td></tr><tr><td>🧑‍💻 <strong>Für Entwickler</strong></td><td>API pro Plattform, <code>SurfPlayer</code>, Feature-APIs, Config-Store, Übersetzungen, Monitoring</td><td><a href="entwickler/README.md">README.md</a></td></tr><tr><td>⚙️ <strong>Betrieb</strong></td><td>Deployment-Runbook, Umgebungsvariablen, Monitoring-Stack, Dashboards, Testnetzwerk</td><td><a href="betrieb/README.md">README.md</a></td></tr></tbody></table>

## Verwandte Spaces

* [surf-chat](../surf-chat/README.md) – Chat-API (Teil von surf-core, eigener Space)
* [surf-api](../surfapi/README.md) – Grundlage aller Plugins (Gradle-Plugin, Komponenten, GUIs)
