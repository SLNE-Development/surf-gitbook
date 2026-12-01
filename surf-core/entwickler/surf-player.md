---
description: >-
  SurfPlayer ist der netzwerkweite Spieler von surf-core: eine Value-Class um die
  UUID, die alle Feature-Capabilities implementiert.
icon: user-astronaut
---

# SurfPlayer

`SurfPlayer` (`dev.slne.surf.core.api.player.SurfPlayer`) ist das zentrale Spielerobjekt im Surf-Netzwerk. Es ist an keine Plattform gebunden und funktioniert auf Paper, Minestom und Velocity.

`SurfPlayer` ist eine Value-Class um die UUID des Spielers: Sie kann jederzeit kostenlos erzeugt werden, hält keinen Zustand und wird nie gecacht. Zwei Instanzen mit derselben UUID sind gleich. Online- und Offline-Spieler sind derselbe Typ. Alle Daten werden erst beim Abfragen über die **Capabilities** gelesen: eine pro Feature, alle von `SurfPlayer` implementiert.

`SurfPlayer` ist mit kotlinx.serialization serialisierbar (als UUID).

## Spieler abrufen

```kotlin
// Online oder offline
val player: SurfPlayer = SurfCoreApi.player(uuid)   // oder SurfPlayer(uuid)

// Nur online
val online: SurfPlayer? = SurfCoreApi.player(uuid).takeIf { it.isOnline }
val byName: SurfPlayer? = SurfCoreApi.onlinePlayer("Steve")

// Beliebiger Spieler nach Name (suspend)
val any: SurfPlayer? = SurfCoreApi.player("Steve")

// Aus einem Plattform-Spieler (Paper, Velocity, Minestom)
val fromPlatform: SurfPlayer = bukkitPlayer.surfPlayer
```

Die Plattform-Hilfen (`surfPlayer`, `bukkitPlayer`, `velocityPlayer`, `minestomPlayer`) und die Befehlsargumente `playerArgument`/`offlinePlayerArgument` sind unter [Plattform-APIs](plattform-apis.md) beschrieben.

## Online-Status (PresenceCapability)

Diese Eigenschaften werden ohne Suspend aus der netzwerkweiten Session-Map gelesen. Sie sind günstig, können einer Änderung auf einem anderen Server aber einige Millisekunden hinterherhinken. Solange der Spieler offline ist, sind sie `null` bzw. `false`.

| Eigenschaft | Typ | Beschreibung |
| --- | --- | --- |
| `uuid` | `UUID` | Eindeutige Spieler-UUID |
| `isOnline` | `Boolean` | Ob der Spieler mit dem Netzwerk verbunden ist (ignoriert Vanish, siehe `SurfCoreApi.canSee`) |
| `name` | `String?` | Name, mit dem der Spieler verbunden ist; für Offline-Spieler `lastKnownName()` |
| `currentServer` | `SurfServer?` | Backend-Server, auf dem der Spieler ist (`null` auch zwischen zwei Servern) |
| `currentProxy` | `SurfProxyServer?` | Proxy, über den der Spieler verbunden ist (`null` auf einem Standalone-Server) |
| `connectedSince` | `OffsetDateTime?` | Seit wann der Spieler mit dem Netzwerk verbunden ist |

Den Servernamen erhältst du über `player.currentServer?.name`.

### Nachricht senden

```kotlin
fun sendText(text: Component)
inline fun PresenceCapability.sendText(text: SurfComponentBuilder.() -> Unit)
```

Sendet eine Nachricht an den Spieler, egal auf welchem Server er ist (über Redis). Ist er offline, passiert nichts. Die Builder-Variante importierst du aus `dev.slne.surf.core.api.player.sendText`.

### Spieler weiterleiten

```kotlin
suspend fun send(server: SurfServer): SurfServerConnectResult
suspend fun send(proxy: SurfProxyServer): SurfProxyServerConnectionResult
```

Verschiebt den Spieler auf einen Backend-Server bzw. transferiert ihn auf einen anderen Proxy und wartet auf das Ergebnis. Die Ergebnis-Status sind unter [Server](features/server.md#verbindungsergebnisse) beschrieben.

```kotlin
val lobby = SurfCoreApi.getServerWithLeastPlayers("lobby") ?: return
val result = surfPlayer.send(lobby)
```

## Gespeicherte Daten (HistoryCapability)

Diese Daten speichert der Microservice; jeder Aufruf ist eine Suspend-Funktion.

```kotlin
suspend fun firstSeen(): OffsetDateTime?      // erster Beitritt, null wenn nie beigetreten
suspend fun lastSeen(): OffsetDateTime?       // jetzt, falls online, sonst letzter Logout
suspend fun lastKnownName(): String?          // aktueller, sonst letzter Name, sonst Mojang
suspend fun nameHistory(): NameHistory        // Namen, mit denen der Spieler beigetreten ist
suspend fun ipHistory(): IpAddressHistory     // IP-Adressen, von denen er beigetreten ist
suspend fun textureHistory(): TextureHistory  // Skins, mit denen er beigetreten ist
```

Dieselben Methoden gibt es mit UUID-Parameter auf `SurfHistoryApi`; die Online-Status-Methoden entsprechend auf `SurfPresenceApi` (beide in `dev.slne.surf.core.api.player`). Bevorzuge die Capabilities.

## Feature-Capabilities

Jedes Feature hat eine Capability, deren Methoden an die Feature-API delegieren. Ist ein Feature auf dem Server abgeschaltet, werfen auch seine Capability-Methoden eine [`FeatureDisabledException`](feature-schalter.md). Ein Feature, das die Plattform gar nicht hostet, ist dort nicht nutzbar; siehe die [Plattform-Matrix](feature-apis.md#plattform-matrix).

### ChatCapability

```kotlin
val cachedIgnoreList: List<IgnoreListEntry>       // Ignore-Liste aus dem Cache dieses Servers
suspend fun ignoreList(): List<IgnoreListEntry>   // lädt und cacht die Ignore-Liste
suspend fun sendSignedMessage(targetUuid: UUID, signedMessage: SignedMessage, contentComponent: Component)
```

Details: [Chat](features/chat.md)

### ClanCapability

```kotlin
suspend fun clan(): Clan?
suspend fun clanMember(): ClanMember?
suspend fun clanInvites(): List<ClanInvite>
suspend fun clanInvite(clanName: String): ClanInvite?
suspend fun createClan(name: String, tag: String, additional: ClanCreateBuilder.() -> Unit = {}): ClanCreationResult
```

Details: [Clans](features/clan.md)

### ConnectionCapability

```kotlin
suspend fun discordConnection(): DiscordConnection?
suspend fun twitchConnection(): TwitchConnection?
suspend fun <T : SocialConnection> socialConnection(connectionClass: Class<T>): T?
suspend inline fun <reified T : SocialConnection> ConnectionCapability.socialConnection(): T?
```

Details: [Verknüpfte Konten](features/connection.md)

### ContentCreatorCapability

```kotlin
fun contentCreator(): ContentCreator?
val isLive: Boolean
fun liveTag(space: Boolean = true): Component
```

Details: [Content Creator](features/contentcreator.md)

### FriendsCapability

```kotlin
val receivedFriendRequests: ObjectSet<FriendRequest>
val sentFriendRequests: ObjectSet<FriendRequest>
val friendships: ObjectSet<Friendship>
val onlineFriendUuids: ObjectSet<UUID>
val friendNotificationsEnabled: Boolean
val friendSoundsEnabled: Boolean
val friendRequestNotificationsEnabled: Boolean

suspend fun sendFriendRequest(target: UUID): FriendRequestCreateResult
suspend fun revokeFriendRequest(target: UUID): FriendRequestRemoveResult
suspend fun acceptFriendRequest(sender: UUID): FriendRequestStateResult
suspend fun declineFriendRequest(sender: UUID): FriendRequestStateResult
suspend fun removeFriendship(friend: UUID): FriendshipRemoveResult
fun hasSentFriendRequest(target: UUID): Boolean
fun hasReceivedFriendRequest(sender: UUID): Boolean
fun findFriendship(friend: UUID): Friendship?
fun hasFriendship(friend: UUID): Boolean
```

Details: [Freunde](features/friends.md)

### MinimapCapability

```kotlin
fun minimapLevelId(): Int?   // zuletzt an die Minimap-Mods gesendete Level-ID, null wenn offline
```

Details: [Minimap](features/minimap.md)

### NametagCapability

```kotlin
fun preventNametagUpdates()
fun allowNametagUpdates()
fun setNametagVisibility(visibility: NametagVisibility)
fun resetNametagVisibility()
```

Details: [Nametags](features/nametag.md)

### PlaytimeCapability

```kotlin
val isAfk: Boolean
fun playtimeSession(): PlaytimeSession?
suspend fun totalPlaytime(): Long                       // Sekunden
suspend fun playtimeOnServer(server: String): Long      // Sekunden
suspend fun playtimeInCategory(category: String): Long  // Sekunden
suspend fun playtimeSessions(): ObjectSet<PlaytimeSession>
suspend fun loginStreak(): PlaytimeStreak?
```

Details: [Spielzeit](features/playtime.md)

### ProfileCapability

```kotlin
fun openProfileMenu()   // öffnet das eigene Profilmenü, wenn der Spieler auf diesem Server ist
```

Details: [Profil](features/profile.md)

### QueueCapability

```kotlin
suspend fun enqueue(serverName: String): Boolean
suspend fun enqueue(serverName: String, priority: Int): Boolean
suspend fun dequeue(serverName: String): Boolean
suspend fun isQueued(serverName: String): Boolean
suspend fun queuePosition(serverName: String): Int?   // 0-basiert, null wenn nicht in der Queue
```

Details: [Queue](features/queue.md)

### SettingsCapability

```kotlin
fun <T : Any> setting(key: SettingKey<T>): T
suspend fun <T : Any> loadSetting(key: SettingKey<T>): T
suspend fun <T : Any> saveSetting(key: SettingKey<T>, value: T)
fun openSettingsMenu()
```

Details: [Einstellungen](features/settings/README.md)

### TabCapability

```kotlin
fun updateTabEntry()            // Tab-Eintrag auf diesem Server neu rendern
fun broadcastTabEntryUpdate()   // Tab-Eintrag auf allen Servern neu rendern
```

Details: [Tab-Liste](features/tab.md)

### VanishCapability

```kotlin
val isVanished: Boolean   // irgendwo im Netzwerk vanished
```

Details: [Vanish](features/vanish.md)

## Beispiel

```kotlin
val player = SurfCoreApi.player(uuid)

if (player.isOnline && !player.isVanished) {
    player.sendText { text("Hallo!") }
}

val clan = player.clan()
val firstSeen = player.firstSeen()
val pings = player.setting(SettingKeys.CHAT_PINGS)
```

## Externe Links

* [GitHub – SurfPlayer.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/player/SurfPlayer.kt)
* [GitHub – PresenceCapability.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/player/PresenceCapability.kt)
* [GitHub – HistoryCapability.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/player/HistoryCapability.kt)
