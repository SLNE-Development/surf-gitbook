---
description: >-
  Wann eine FeatureDisabledException geworfen wird, wie du sie abfängst und wie
  du mit SurfFeatures prüfst, ob ein Feature auf dem Server läuft.
icon: toggle-on
---

# Feature-Schalter und FeatureDisabledException

Jedes Feature von surf-core (außer dem Kern) kann pro Server oder Kategorie abgeschaltet werden. Die Schalter liegen im Config-Store (Pseudo-Feature `features`) und werden einmal beim Start des Servers ausgewertet; eine Änderung wirkt erst nach einem Neustart. Wie das Team die Schalter setzt, steht unter [Konfiguration](../team/konfiguration.md), welche Features es gibt unter [Features](../ueberblick/features.md).

Ein abgeschaltetes Feature lädt auf dem Server nichts. Damit ein Plugin das sofort merkt und nicht still falsche Werte bekommt, wirft **jeder Aufruf** seiner API eine `FeatureDisabledException`.

## Wann wird geworfen?

`FeatureDisabledException` (`dev.slne.surf.core.api.feature`) ist eine `IllegalStateException` mit den Eigenschaften `feature` und `server`:

```kotlin
class FeatureDisabledException(val feature: String, val server: String) :
    IllegalStateException("$feature is disabled on $server")
```

Sie wird geworfen, wenn auf einem Server, auf dem das Feature aus ist,

- eine Methode der Feature-API aufgerufen wird (`SurfClanApi.findClanByTag(…)`, `SurfCoreApi.clans.…`; ausgenommen `equals`, `hashCode`, `toString`),
- eine Methode der zugehörigen Capability auf einem [`SurfPlayer`](surf-player.md) aufgerufen wird (`player.clan()`, `player.isVanished`, …), da diese an die API delegiert,
- `JoinRequirements.register` oder `JoinRequirements.check` aufgerufen wird und das Feature `join` aus ist (siehe [Join-Requirements](join-requirements.md)).

Ein Feature gilt auch dann als aus, wenn es zwar eingeschaltet ist, aber nicht starten kann, weil ein Feature fehlt, das es braucht:

| Feature | braucht (auf derselben Plattform) |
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

Abhängigkeiten, die die Plattform gar nicht hostet, werden ignoriert.

{% hint style="warning" %}
Features, die eine Plattform **gar nicht** hostet (z. B. Chat auf Velocity), sind nicht „abgeschaltet“: Dort gibt es keine `FeatureDisabledException`, die API ist aber trotzdem nicht nutzbar. Welche Plattform welches Feature hostet, zeigt die [Plattform-Matrix](feature-apis.md#plattform-matrix).
{% endhint %}

## Prüfen, ob ein Feature läuft

`SurfFeatures` (`dev.slne.surf.core.api.feature.SurfFeatures`):

```kotlin
fun isEnabled(feature: String): Boolean      // läuft das Feature hier?
fun enabledFeatures(): Set<String>           // alle laufenden Features (leer, bis entschieden)
fun disabledFeatures(): Set<String>          // gehostete, aber abgeschaltete Features
fun requireEnabled(feature: String)          // wirft FeatureDisabledException, wenn aus
```

`isEnabled` ist `true`, solange der Server seine Features noch nicht festgelegt hat (surf-core entscheidet das beim Laden), und für Features, die die Plattform nicht hostet. `false` heißt also immer: auf diesem Server gehostet, aber aus.

Die Namen der Features sind die Namen der Schalter, z. B. `chat`, `clan`, `connection`, `contentcreator`, `friends`, `minimap`, `nametag`, `playtime`, `profile`, `queue`, `settings`, `tab`, `vanish`, `join`, `bitmap`, `essentials`, `deathmessages`, `discord-link`, `commandcontrol`, `maintenance`, `premium`, `i18n` und `monitoring`. Für `join` gibt es die Konstante `JoinRequirements.FEATURE`.

## Abfangen

Für optionale Integrationen prüfst du vorher:

```kotlin
import dev.slne.surf.core.api.feature.SurfFeatures

if (SurfFeatures.isEnabled("clan")) {
    SurfClanApi.registerListener(ClanCreatedListener { clan -> announce(clan) })
}
```

Wo du nicht vorher prüfen kannst, fängst du die Exception:

```kotlin
import dev.slne.surf.core.api.feature.FeatureDisabledException

val tag = try {
    SurfCoreApi.player(uuid).clan()?.tag
} catch (e: FeatureDisabledException) {
    null // Clans laufen auf diesem Server nicht (e.feature, e.server)
}
```

Für ein Plugin, das ohne das Feature nicht sinnvoll läuft, kannst du beim Start `SurfFeatures.requireEnabled("clan")` aufrufen und den Start abbrechen lassen.

## Externe Links

* [GitHub – SurfFeatures.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/feature/SurfFeatures.kt)
