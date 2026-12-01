---
description: >-
  Welche Befehle Spieler sehen und ausführen dürfen: Befehlsgruppen, Allow-Lists pro
  Server oder Kategorie und /surfcore commandcontrol.
icon: filter
---

# Commandcontrol

Commandcontrol (Feature `commandcontrol`, nur **Paper**) legt fest, welche Befehle ein Spieler sieht (Befehlsbaum, Tab-Vervollständigung) und ausführen darf. Alles andere antwortet wie ein unbekannter Befehl.

Wer `surf.core.commandcontrol.bypass` hat (auch Operatoren und `*`), wird nicht gefiltert.

## Konzepte

### Befehlsgruppen

Eine **Befehlsgruppe** besteht aus:

| Teil | Bedeutung |
| --- | --- |
| Name | `[a-z0-9_-]`, höchstens 64 Zeichen |
| Permission | wer die Gruppe nutzen darf; leer (`everybody`) = alle Spieler |
| Befehle | Liste von Befehls-Labels ohne `/`, klein geschrieben, z. B. `msg`, `w`. Für `//wand` schreibst du `/wand` |
| Scope | `global`, `category:<name>` oder `server:<name>` |

Ein Spieler darf die **Vereinigung** der Befehle aller Gruppen nutzen, deren Permission er hat oder die keine Permission verlangen.

### Auflösung pro Server

* Pro Gruppenname gewinnt die Zeile mit dem spezifischsten Scope, der auf den Server passt: Server vor Kategorie vor global.
* Eine Gruppe **ohne Befehle** schaltet die Gruppe in diesem Scope ab.
* So bekommt jeder Server die netzwerkweiten Gruppen plus seine eigenen Allow-Lists.

### Standardgruppen

Beim Start legt der Microservice im Scope `global` für jeden surf-core-Befehl eine Gruppe an, die genau die Permission des Befehls verlangt (z. B. `friend` → `surf.core.command.friend`, `teamchat` → `/teamchat`, `/tc` mit `surf.core.team.teamchat`, `surfcore` → `surf.core.admin`). Ein frisches Netzwerk zeigt Spielern also genau die surf-core-Befehle, die ihre LuckPerms-Gruppe erlaubt. Befehle von Vanilla und anderen Plugins bleiben verborgen, bis eine Gruppe sie öffnet.

Standardgruppen, die niemand bearbeitet hat, folgen den Standards neuer Versionen. Bearbeitete Gruppen werden nie überschrieben. Löschst du eine Standardgruppe global, bleibt sie als bearbeitete Gruppe ohne Befehle erhalten und wird nicht neu angelegt.

### Slash-Befehle

Der Config-Store-Wert `allowSlashCommands` (Feature `commandcontrol`, Standard `false`) öffnet alle `//…`-Befehle (z. B. WorldEdit) für alle Spieler:

```shell
/surfcore config set commandcontrol allowSlashCommands true --server build01
```

## Befehle

`/surfcore commandcontrol …`. Der Scope steht am Ende: `--server <name>`, `--category <name>` oder `--global` (Standard).

| Befehl | Argumente | Permission | Beschreibung |
| --- | --- | --- | --- |
| `/surfcore commandcontrol list` | `[--server <s>\|--category <c>\|--global]` | `surf.core.admin.commandcontrol.list` | Ohne Scope: die wirksamen Gruppen dieses Servers und ihre Herkunft. Mit Scope: die dort gespeicherten Gruppen |
| `/surfcore commandcontrol set` | `<group> <permission\|everybody> <commands...> [scope]` | `surf.core.admin.commandcontrol.set` | Legt eine Gruppe im Scope an oder ersetzt sie |
| `/surfcore commandcontrol add` | `<group> <commands...> [scope]` | `surf.core.admin.commandcontrol.add` | Fügt Befehle hinzu; gibt es die Gruppe im Scope noch nicht, startet sie als Kopie der Gruppe, die dieser Server nutzt |
| `/surfcore commandcontrol remove` | `<group> <commands...> [scope]` | `surf.core.admin.commandcontrol.remove` | Entfernt Befehle aus der Gruppe dieses Scopes |
| `/surfcore commandcontrol delete` | `<group> [scope]` | `surf.core.admin.commandcontrol.delete` | Löscht die Gruppe dieses Scopes |
| `/surfcore commandcontrol reload` | – | `surf.core.admin.commandcontrol.reload` | Alle Server laden ihre Gruppen neu |

Jede Änderung geht über den Microservice, der sie ankündigt. Alle betroffenen Server laden ihre Gruppen neu, melden die Permissions der Gruppen an LuckPerms und schicken allen Spielern den neuen Befehlsbaum – **ohne Neustart**. `reload` brauchst du nur, wenn jemand die Datenbank direkt geändert hat.

## Beispiele

`/warp` und `/warps` für alle Spieler, aber nur auf den Event-Servern:

```shell
/surfcore commandcontrol set warp everybody warp warps --category event
```

WorldEdit-Befehle für Builder auf einem Bauserver:

```shell
/surfcore commandcontrol set worldedit surf.build.worldedit /wand /pos1 /pos2 /set --server build01
```

Einen Befehl zur globalen Gruppe `msg` hinzufügen:

```shell
/surfcore commandcontrol add msg message
```

Die Gruppe `lastseen` auf einem Server abschalten: Zuerst die globale Gruppe dort als Kopie anlegen, dann ihre Befehle entfernen. Eine Gruppe ohne Befehle ist in diesem Scope aus.

```shell
/surfcore commandcontrol add lastseen lastseen --server lobby01
/surfcore commandcontrol remove lastseen lastseen --server lobby01
```

Wirksame Gruppen dieses Servers ansehen bzw. alles, was für die Kategorie `event` gespeichert ist:

```shell
/surfcore commandcontrol list
/surfcore commandcontrol list --category event
```

{% hint style="info" %}
`remove` wirkt nur auf eine Gruppe, die im angegebenen Scope gespeichert ist. Gibt es dort keine, wird der Befehl abgelehnt. Um eine globale Gruppe nur auf einem Server zu ändern, legst du sie dort mit `set` (oder `add`) an.
{% endhint %}

## Ohne Microservice

Ein Server lädt seine Gruppen beim Start vom Microservice (Zeitlimit 10 Sekunden) und legt eine Kopie unter `cache/commandcontrol.json` im Plugin-Ordner ab. Ist der Microservice nicht erreichbar, startet er mit dieser Kopie und versucht es alle 30 Sekunden erneut. Beim allerersten Start ohne Kopie gibt es keine Gruppen: Dann sehen nur Spieler mit Bypass Befehle.
