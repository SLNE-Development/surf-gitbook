---
description: >-
  Die Connection-API liefert die Discord- und Twitch-Konten, die Spieler mit
  ihrem Minecraft-Account verknüpft haben.
icon: link
---

# Verknüpfte Konten

Das Feature `connection` verwaltet die Social-Media-Konten (Discord, Twitch), die Spieler mit ihrem Minecraft-Account verknüpft haben. Die Befehle dazu laufen auf **Velocity**. Die Lese-Methoden der API fragen den Microservice und werden auch auf Paper und Minestom genutzt (siehe [Plattform-Matrix](../feature-apis.md#plattform-matrix)). Paket: `dev.slne.surf.core.api.connection`.

## Einstieg

```kotlin
import dev.slne.surf.core.api.connection.SurfConnectionApi   // oder SurfCoreApi.connections

val discord = SurfCoreApi.player(uuid).discordConnection()   // ConnectionCapability
```

## Methoden

```kotlin
suspend fun <T : SocialConnection> findConnection(uuid: UUID, connectionClass: Class<T>): T?
suspend fun findDiscordConnection(uuid: UUID): DiscordConnection?
suspend fun findTwitchConnection(uuid: UUID): TwitchConnection?
```

`null` heißt: kein Konto dieses Typs verknüpft (oder der Typ wird nicht unterstützt).

### ConnectionCapability

```kotlin
suspend fun discordConnection(): DiscordConnection?
suspend fun twitchConnection(): TwitchConnection?
suspend fun <T : SocialConnection> socialConnection(connectionClass: Class<T>): T?
suspend inline fun <reified T : SocialConnection> ConnectionCapability.socialConnection(): T?
```

### Typen

| Typ | Felder |
| --- | --- |
| `SocialConnection` | `userName` (abstrakte Basisklasse) |
| `DiscordConnection` | `discordName`, `discordId: Long` |
| `TwitchConnection` | `twitchName`, `twitchId: Long` |

## Events

Die Connection-API hat keine Events.

## Beispiel

```kotlin
val player = SurfCoreApi.player(uuid)

val twitch = player.socialConnection<TwitchConnection>()
if (twitch != null) {
    player.sendText { text("Dein Twitch-Konto: "); variableValue(twitch.twitchName) }
}
```

## Externe Links

* [GitHub – Connection-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/connection)
