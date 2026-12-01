---
description: >-
  Die Tab-API von surf-core: eigene Platzhalter für Header und Footer der
  Tab-Liste und Eingriffe in die Tab-Einträge der Spieler.
icon: table-list
---

# Tab-Liste

Das Feature `tab` zeichnet die Tab-Liste: Header, Footer und die Einträge der Spieler. Über die API registrierst du eigene Platzhalter und beeinflusst Name und Reihenfolge der Einträge. Es läuft auf **Paper** und **Minestom** und braucht `clan`, `contentcreator` und `playtime` auf demselben Server. Paket: `dev.slne.surf.core.api.tab`.

## Einstieg

```kotlin
import dev.slne.surf.core.api.tab.SurfTabApi   // oder SurfCoreApi.tab
```

## SurfTabApi

```kotlin
fun registerPlaceholder(placeholder: TabPlaceholder)
fun unregisterPlaceholder(placeholder: TabPlaceholder)
fun invalidate(vararg placeholders: TabPlaceholder)
fun updateTabEntry(playerUuid: UUID)
fun broadcastTabEntryUpdate(playerUuid: UUID)
```

- `registerPlaceholder` macht den Platzhalter in Header- und Footer-Vorlagen als `<tagName>` verfügbar und rendert alle Vorlagen neu, die ihn verwenden. Wirft `IllegalArgumentException`, wenn der Name schon registriert oder nicht kleingeschrieben ist; Namen eingebauter Platzhalter sind reserviert.
- `invalidate` meldet, dass sich Werte geändert haben können. Vorlagen werden neu gerendert, gesendet wird nur, wenn sich das Ergebnis geändert hat.
- `updateTabEntry` rendert den Eintrag eines Spielers auf diesem Server neu (gesendet nur bei sichtbarer Änderung), `broadcastTabEntryUpdate` fordert das auf allen Servern an.

### TabCapability

```kotlin
fun updateTabEntry()
fun broadcastTabEntryUpdate()
```

## Platzhalter

```kotlin
interface TabPlaceholder {
    val tagName: String            // ohne spitze Klammern, kleingeschrieben, eindeutig
    val updates: UpdateCondition   // wann sich der Wert geändert haben kann
    fun value(): Component
}

fun tabPlaceholder(tagName: String, updates: UpdateCondition, value: () -> Component): TabPlaceholder
```

Der neue Wert wird mit dem vorherigen verglichen; unveränderte Platzhalter lösen keine Aktualisierung aus.

| `UpdateCondition` | Neu auswerten |
| --- | --- |
| `Never` | nie (nur einmal beim ersten Auswerten) |
| `OnDemand` | nur nach `SurfTabApi.invalidate(…)` |
| `Every(interval)` | nach jedem Intervall (`interval` muss positiv sein) |
| `OnEvent(type, matches)` / `UpdateCondition.onEvent<E> { … }` | wenn ein Event des Typs `E` über den `SurfEventBus` von surf-api läuft (`E : dev.slne.surf.api.core.event.SurfEvent`, z. B. `PlayerVanishEvent`) und `matches` zutrifft. Die Netzwerk-Events von `SurfCoreApi` gehören nicht dazu. |
| `AnyOf(conditions)` / `a + b` | wenn eine der Bedingungen auslöst |

`invalidate` wirkt bei allen Bedingungen als zusätzlicher Auslöser.

## Events

```kotlin
class TabEntryRenderEvent(val playerUuid: UUID, var name: Component, var order: Int) :
    SurfAsyncEvent(), SurfCancellableEvent {
    var decorate: Boolean = true
}
```

Wird gefeuert, bevor der Tab-Eintrag eines Spielers angezeigt wird; Listener dürfen suspendieren.

- `name` ist anfangs der Anzeigename des Spielers, `order` sein LuckPerms-Gewicht (negative Gewichte unverändert), plus 1.000.000 für vanished Spieler. Höhere `order` steht weiter oben. Paper akzeptiert nur nicht-negative Werte und zeigt negative als 0.
- Mit `decorate = false` wird `name` genau so angezeigt, ohne die eingebauten Zusätze.
- Abbrechen verhindert, dass die Tab-Liste den Eintrag aktualisiert, z. B. wenn dein Plugin Einträge selbst verwaltet.

Rufe `updateTabEntry` auf, wenn sich die Daten geändert haben, die dein Listener beisteuert.

```kotlin
SurfEventBus.onAsync<TabEntryRenderEvent> { event ->
    val rank = rankOf(event.playerUuid) ?: return@onAsync
    event.name = buildText { append(rank.prefix); append(event.name) }
}
```

## Beispiel

```kotlin
object OnlineStaffPlaceholder : TabPlaceholder {
    override val tagName = "online_staff"
    override val updates = UpdateCondition.Every(10.seconds) + UpdateCondition.onEvent<PlayerVanishEvent>()
    override fun value() = Component.text(onlineStaffCount())
}

SurfTabApi.registerPlaceholder(OnlineStaffPlaceholder)   // in Vorlagen: <online_staff>
```

## Externe Links

* [GitHub – Tab-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/tab)
