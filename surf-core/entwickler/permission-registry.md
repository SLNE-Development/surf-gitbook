---
description: >-
  Wie surf-core seine Permission-Knoten auf allen Plattformen bekannt macht und
  wie du in eigenen Plugins Permissions registrierst.
icon: key
---

# Permissions registrieren

Damit LuckPerms Permission-Knoten in der Tab-Vervollständigung und im Web-Editor vorschlägt, muss es sie kennen. surf-core sorgt dafür für alle eigenen Knoten auf Paper, Velocity und Minestom gleichermaßen. Diese Seite beschreibt, wie das funktioniert und was du in eigenen Plugins tust.

## Wie surf-core es macht

Alle Knoten von surf-core werden in einer einzigen Registry deklariert (`SurfPermissionRegistry`, Objekt `CorePermissions` in `surf-core-core-common`), pro Feature gruppiert:

```kotlin
object CorePermissions : SurfPermissionRegistry by permissionRegistry() {
    object Nametag {
        val ADMIN_RELOAD = create("surf.core.admin.nametag.reload")
    }
}
```

`create(node)` deklariert den Knoten (idempotent) und gibt ihn zurück. Beim Start meldet jede Plattform alle deklarierten Knoten an, später deklarierte Knoten folgen automatisch:

| Plattform | Wie die Knoten bekannt gemacht werden |
| --- | --- |
| Paper | Jeder Knoten wird als Bukkit-`Permission` angelegt, falls es ihn noch nicht gibt. |
| Velocity, Minestom | Jeder Knoten wird einmal über die LuckPerms-API auf der Gruppe `default` geprüft (Ergebnis verworfen). Dabei nimmt LuckPerms ihn in seine Liste bekannter Permissions auf. |

Ohne LuckPerms bleiben die Knoten auf Velocity und Minestom unbekannt; surf-core loggt das als Warnung. Die vollständige Liste der Knoten steht in der [Permission-Referenz](../berechtigungen/README.md).

{% hint style="info" %}
`SurfPermissionRegistry` und `CorePermissions` sind **nicht** Teil der veröffentlichten API (`surf-core-api-*`), sondern intern. Eigene Plugins nutzen die Mittel ihrer Plattform, siehe unten.
{% endhint %}

## In eigenen Plugins

### Namensschema

surf-core verwendet für seine Knoten dieses Schema; halte dich in eigenen Plugins an dasselbe Muster mit deinem eigenen Präfix:

| Art | Schema bei surf-core |
| --- | --- |
| Spielerbefehl | `surf.core.command.<feature>[.<sub>]` |
| Team-Befehl | `surf.core.team.<name>` |
| Admin-Aktion | `surf.core.admin.<feature>.<action>` |
| Sonstiges (Bypass, Sichtbarkeit) | `surf.core.<feature>.<name>` |

Verwende für eigene Plugins nicht das Präfix `surf.core.`.

{% tabs %}
{% tab title="Paper" %}
Auf Paper registrierst du Knoten als Bukkit-Permissions. surf-api bringt dafür `PermissionRegistry` mit:

```kotlin
import dev.slne.surf.api.paper.permission.PermissionRegistry

object MyPermissions : PermissionRegistry() {
    val COMMAND_EVENT = create("myplugin.command.event")
    val EVENT_BYPASS = create("myplugin.event.bypass")
}
```

`PermissionRegistry.create` legt die Bukkit-Permission an und wirft, wenn es sie schon gibt. Ist das möglich (z. B. weil ein anderes Plugin denselben Knoten anlegt), nutze die Hilfe aus `surf-core-api-paper`, die eine bestehende Permission zurückgibt:

```kotlin
import dev.slne.surf.core.api.paper.util.getOrCreatePermission

val permission = Bukkit.getPluginManager().getOrCreatePermission("myplugin.event.bypass")
```
{% endtab %}

{% tab title="Velocity / Minestom" %}
Velocity und Minestom haben keine API zum Registrieren von Permissions, und surf-core stellt dafür keine öffentliche API bereit. LuckPerms lernt einen Knoten, sobald er einmal geprüft wird. Du kannst das wie surf-core beim Start selbst auslösen:

```kotlin
import net.luckperms.api.LuckPermsProvider
import net.luckperms.api.query.QueryOptions

val nodes = listOf("myplugin.command.event", "myplugin.event.bypass")

val luckPerms = LuckPermsProvider.get()
val group = luckPerms.groupManager.getGroup("default")
val permissionData = group?.cachedData?.getPermissionData(QueryOptions.nonContextual())
nodes.forEach { permissionData?.checkPermission(it) }
```

LuckPerms verarbeitet die Knoten asynchron; sie erscheinen nach kurzer Zeit in den Vorschlägen.
{% endtab %}
{% endtabs %}

### Permissions prüfen

Geprüft wird wie gewohnt über die Plattform (`hasPermission`). In surf-core-APIs, die einen Spieler vor dem Beitritt betreffen, gibt es eigene Prüfungen, z. B. `JoinAttempt.hasPermission` in den [Join-Requirements](join-requirements.md).

## Externe Links

* [GitHub – SurfPermissionRegistry.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/core/core-common/src/main/kotlin/dev/slne/surf/core/core/common/permission/SurfPermissionRegistry.kt)
* [GitHub – CorePermissions.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/core/core-common/src/main/kotlin/dev/slne/surf/core/core/common/permission/CorePermissions.kt)
* [GitHub – docs/command-conventions.md](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/docs/command-conventions.md)
