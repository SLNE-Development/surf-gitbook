---
description: >-
  Die Nametag-API steuert die Namensschilder über den Köpfen der Spieler:
  Aktualisierungen anhalten und die Sichtbarkeit überschreiben.
icon: tag
---

# Nametags

Das Feature `nametag` zeichnet die Namensschilder (Nametags) der Spieler auf Packet-Ebene. Über die API kannst du Aktualisierungen anhalten und die Sichtbarkeit eines Nametags für alle Betrachter überschreiben.

Die API liegt im Paket `dev.slne.surf.core.api.nametag` und läuft auf **Paper** und **Minestom**, nicht auf Velocity (siehe [Plattform-Matrix](../feature-apis.md#plattform-matrix)). Das Feature braucht `settings`, `clan` und `contentcreator` auf demselben Server.

## Einstieg

```kotlin
import dev.slne.surf.core.api.nametag.SurfNametagApi
import dev.slne.surf.core.api.nametag.nametag.NametagVisibility

SurfNametagApi.setNametagVisibility(uuid, NametagVisibility.NEVER)   // oder SurfCoreApi.nametags
SurfCoreApi.player(uuid).setNametagVisibility(NametagVisibility.NEVER) // NametagCapability
```

## Methoden

### Aktualisierungen anhalten

```kotlin
fun preventNametagUpdates(playerUuid: UUID)
fun allowNametagUpdates(playerUuid: UUID)
```

`preventNametagUpdates` hält die Aktualisierung des Nametags von `playerUuid` an, bis `allowNametagUpdates` aufgerufen wird.

### Sichtbarkeit überschreiben

```kotlin
fun setNametagVisibility(playerUuid: UUID, visibility: NametagVisibility)
fun resetNametagVisibility(playerUuid: UUID)
```

`setNametagVisibility` zeigt den Nametag von `playerUuid` für **alle** Betrachter mit der angegebenen Sichtbarkeit an, statt der konfigurierten. Betrachter, die den Nametag schon sehen, werden sofort aktualisiert. Die Überschreibung gilt, bis `resetNametagVisibility` aufgerufen wird oder der Spieler den Server verlässt. `resetNametagVisibility` tut nichts, wenn keine Überschreibung gesetzt ist.

| `NametagVisibility` | Bedeutung |
| --- | --- |
| `ALWAYS` | Der Nametag ist immer sichtbar |
| `NEVER` | Der Nametag ist nie sichtbar |
| `HIDE_FOR_OTHER_TEAMS` | Für Spieler anderer Teams ausgeblendet |
| `HIDE_FOR_OWN_TEAM` | Für Spieler des eigenen Teams ausgeblendet |

### Capability

```kotlin
fun preventNametagUpdates()
fun allowNametagUpdates()
fun setNametagVisibility(visibility: NametagVisibility)
fun resetNametagVisibility()
```

## Events

Die Nametag-API hat keine eigenen Events.

## Beispiel

```kotlin
val player = SurfCoreApi.player(targetUuid)

// Nametag während eines Versteckspiels für alle ausblenden
player.setNametagVisibility(NametagVisibility.NEVER)

// Zurück zur konfigurierten Sichtbarkeit
player.resetNametagVisibility()
```

{% hint style="info" %}
Spieler können fremde Nametags über die Einstellung `SettingKeys.SHOW_NAMETAGS` (`nametag:show-nametags`) selbst ausblenden. Siehe [SettingKeys](settings/setting-keys.md).
{% endhint %}

## Befehle

Die Nametag-Konfiguration lädt das Team mit `/surfcore nametag reload` neu (Permission `surf.core.admin.nametag.reload`), siehe [Team](../../team/README.md).

## Externe Links

* [GitHub – Nametag-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/nametag)
* [GitHub – SurfNametagApi.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/nametag/SurfNametagApi.kt)
