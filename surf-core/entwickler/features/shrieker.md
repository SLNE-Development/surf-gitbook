---
description: >-
  Das Paket api.shrieker enthält die Datentypen für Spieler-Reports.
icon: flag
---

# Reports (shrieker)

Das Paket `dev.slne.surf.core.api.shrieker` enthält nur Datentypen für Spieler-Reports. Es gibt **keinen** Einstiegspunkt `Surf…Api`, keine Capability und keinen Feature-Schalter; die Typen werden vom Microservice für seine Report-Tabelle verwendet.

## Typen

```kotlin
typealias ReportData = Map<Key, String>

data class Report(
    val reporter: UUID,
    val reported: UUID,
    val reportedAt: OffsetDateTime,
    val type: ReportType,
    val reportData: ReportData,
    val resolved: Boolean,
    val resolvedResult: Boolean?,
    val resolvedBy: UUID?,
    val resolvedAt: OffsetDateTime?,
    val internalId: Long,
)
```

`Report` ist mit kotlinx.serialization serialisierbar.

| `ReportType` | `displayName` |
| --- | --- |
| `CHAT` | Chat |
| `TROLLING` | Trolling |
| `SKIN` | Skin |
| `NAME` | Name |
| `BOOSTING` | Boosting/IRL-Trading |
| `EXPLOITING` | Bugusing |
| `CLAN_NAME` | Clan Name |
| `VOICE` | Voicechat |

`ReportType` ist ein `ComponentLike` und rendert den Anzeigenamen in Rot.

## Externe Links

* [GitHub – shrieker](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/shrieker)
