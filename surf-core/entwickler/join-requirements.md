---
description: >-
  Mit JoinRequirement und JoinRequirements legst du fest, wer das Netzwerk oder
  einen Server betreten darf.
icon: door-open
---

# Join-Requirements

Wer das Netzwerk oder einen Server betreten darf, entscheiden **Join-Requirements**: kleine Prüfungen, die jede Plattform für sich verwaltet. surf-core bringt einige mit (Wartung, Whitelist, Discord-Verknüpfung, Neustart, Spielerlimit); eigene Plugins können eigene registrieren. Die API liegt in `surf-core-api-common`, Paket `dev.slne.surf.core.api.join`, und funktioniert auf Paper, Velocity und Minestom.

Wie das Team die eingebauten Requirements bedient, steht unter [Zugang](../team/zugang.md).

## API

```kotlin
fun interface JoinRequirement {
    /** null = darf beitreten, sonst der Grund (Kick- bzw. Disconnect-Nachricht) */
    suspend fun check(attempt: JoinAttempt): Component?
}

interface JoinAttempt {
    val uuid: UUID
    val name: String
    val server: String?
    suspend fun hasPermission(permission: String): Boolean
}

data class JoinDenial(val requirementId: String, val reason: Component)

object JoinRequirements {
    const val FEATURE = "join"
    val ids: List<String>
    fun register(id: String, requirement: JoinRequirement)
    fun unregister(id: String)
    fun isRegistered(id: String): Boolean
    suspend fun check(attempt: JoinAttempt): JoinDenial?
}
```

### JoinAttempt

| Eigenschaft | Bedeutung |
| --- | --- |
| `uuid`, `name` | Der Spieler, der beitreten will |
| `server` | Auf dem Proxy: `null` beim Netzwerk-Login, sonst der Name des Ziel-Backends (erster Server oder Serverwechsel). Auf einem Backend immer der lokale Server. |
| `hasPermission(permission)` | Ob der Spieler die Permission hat, auch solange er noch nicht online ist |

## Registrierung und Reihenfolge

```kotlin
JoinRequirements.register("event-closed", myRequirement)
JoinRequirements.unregister("event-closed")
```

- `id` darf nicht leer sein. Ist die `id` schon registriert, wird das Requirement ersetzt und behält seine Position.
- Die Requirements werden **in Registrierungsreihenfolge** geprüft. Ein Spieler darf nur beitreten, wenn **alle** `null` zurückgeben; sonst wird er mit dem Grund des **ersten** ablehnenden Requirements abgewiesen. `JoinRequirements.ids` liefert die Reihenfolge.
- Die eingebauten Requirements registriert surf-core beim Aktivieren seiner Features, also vor Plugins, die von surf-core abhängen. Eigene Requirements werden daher nach ihnen geprüft.
- Wirft ein Requirement eine Exception (außer `CancellationException`), wird der Beitritt abgelehnt und die Exception geloggt. Der Spieler sieht eine allgemeine Meldung („Dein Beitritt konnte gerade nicht geprüft werden.“, nur Deutsch). Eine Prüfung, die nicht durchgeführt werden kann, bleibt also geschlossen.
- Entferne dein Requirement beim Deaktivieren deines Plugins mit `unregister`.

{% hint style="warning" %}
Die Requirements gehören zum Feature `join`. Ist es auf dem Server abgeschaltet, prüft dort niemand, und `register` und `check` werfen eine [`FeatureDisabledException`](feature-schalter.md). Prüfe in optionalen Integrationen vorher mit `SurfFeatures.isEnabled(JoinRequirements.FEATURE)`.
{% endhint %}

## Ergebnis und Kick-Nachricht

`check` gibt die Nachricht zurück, die der Spieler sieht. surf-core zeigt sie unverändert an; Übersetzungen musst du selbst wählen. Wie die Ablehnung wirkt, hängt von der Situation ab:

| Situation | Wo geprüft | Folge einer Ablehnung |
| --- | --- | --- |
| Netzwerk-Login | Proxy (Requirements des Proxys, `server = null`) | Verbindung wird getrennt |
| Verbindung zum ersten Server | Proxy (`server = Ziel`), dann das Ziel-Backend | Verbindung wird getrennt |
| Serverwechsel | Proxy (`server = Ziel`), dann das Ziel-Backend | Spieler bleibt auf seinem Server und sieht den Grund im Chat |
| Spieler kommt auf einem Backend an, das der Proxy nicht geprüft hat | Backend selbst | Spieler wird gekickt |

Der Proxy fragt das Ziel-Backend vor der Verbindung über Redis nach seinen Requirements. Ein Backend prüft selbst nur Spieler, die der Proxy nicht geprüft hat, z. B. ohne Proxy (Standalone) oder wenn der Proxy es nicht erreichen konnte.

## Eingebaute Requirements

| Id | Plattform | Lehnt ab |
| --- | --- | --- |
| `maintenance` | Velocity | Netzwerk-Login während der globalen Wartung; Verbindungen zu einem Server in Wartung |
| `whitelist` | Paper | Spieler, die nicht auf der Vanilla-Whitelist stehen, solange sie aktiv ist |
| `discord-link` | Paper | Spieler ohne verknüpften Discord-Account (je nach Einstellung auch ohne Mitgliedschaft auf dem Discord-Server), wo es aktiviert ist |
| `restart` | Paper (Essentials) | alle, während ein Neustart-Countdown läuft oder der Neustart begonnen hat |
| `max-players` | Paper, Minestom | Spieler, solange der Server voll ist |

Die Bypass-Permissions stehen in der [Permission-Referenz](../berechtigungen/README.md).

## Beispiel

Ein Paper-Plugin lässt während eines Events nur Spieler mit einer Permission auf den Server:

```kotlin
import dev.slne.surf.api.core.messages.adventure.buildText
import dev.slne.surf.core.api.feature.SurfFeatures
import dev.slne.surf.core.api.join.JoinAttempt
import dev.slne.surf.core.api.join.JoinRequirement
import dev.slne.surf.core.api.join.JoinRequirements
import net.kyori.adventure.text.Component

object EventClosedRequirement : JoinRequirement {
    const val ID = "myplugin:event-closed"

    @Volatile
    var closed = false

    override suspend fun check(attempt: JoinAttempt): Component? {
        if (!closed) return null
        if (attempt.hasPermission("myplugin.event.bypass")) return null

        return buildText {
            error("Das Event ist gerade geschlossen.")
        }
    }
}

// onEnable
if (SurfFeatures.isEnabled(JoinRequirements.FEATURE)) {
    JoinRequirements.register(EventClosedRequirement.ID, EventClosedRequirement)
}

// onDisable
JoinRequirements.unregister(EventClosedRequirement.ID)
```

Als Lambda geht es auch, da `JoinRequirement` ein `fun interface` ist:

```kotlin
JoinRequirements.register("myplugin:no-guests") { attempt ->
    if (attempt.name.startsWith("Guest")) buildText { error("Gäste sind hier nicht erlaubt.") } else null
}
```

{% hint style="info" %}
`check` ist eine Suspend-Funktion und läuft vor dem Beitritt. Halte sie kurz: Der Proxy wartet höchstens 3 Sekunden auf die Antwort eines Backends und lässt den Spieler danach durch; das Backend prüft ihn dann bei der Ankunft selbst.
{% endhint %}

Welche Requirements auf einem Server registriert sind, zeigt `/surfcore join requirements` bzw. `/surfcorevelocity join requirements` (siehe [Team-Befehle](../team/README.md)).

## Externe Links

* [GitHub – JoinRequirements.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/join/JoinRequirements.kt)
* [GitHub – docs/join-requirements.md](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/docs/join-requirements.md)
