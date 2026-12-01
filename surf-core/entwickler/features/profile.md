---
description: >-
  Die Profil-API öffnet einem Spieler sein Profilmenü.
icon: id-card
---

# Profil

Das Feature `profile` stellt das Profilmenü der Spieler bereit. Es läuft auf **Paper** und **Minestom** und braucht `settings`, `friends` und `playtime` auf demselben Server. Paket: `dev.slne.surf.core.api.profile`.

## Einstieg

```kotlin
import dev.slne.surf.core.api.profile.SurfProfileApi   // oder SurfCoreApi.profile
```

## Methoden

```kotlin
fun openOwnProfileMenu(playerUuid: UUID)
```

Öffnet das eigene Profilmenü des Spielers, wenn er auf diesem Server online ist.

### ProfileCapability

```kotlin
fun openProfileMenu()
```

## Events

Die Profil-API hat keine Events.

## Beispiel

```kotlin
SurfCoreApi.player(uuid).openProfileMenu()
```

## Externe Links

* [GitHub – Profil-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/profile)
