---
description: >-
  Die Freunde-API von surf-core: Freundschaften und Freundschaftsanfragen lesen,
  senden, annehmen und beenden.
icon: user-group
---

# Freunde

Das Feature `friends` verwaltet Freundschaften und Freundschaftsanfragen. Es läuft auf **Paper, Minestom und Velocity** und braucht `settings` und `chat` auf demselben Server (sofern die Plattform sie hostet). Paket: `dev.slne.surf.core.api.friends`.

Nicht-suspendierende Methoden antworten aus den Freundschaften und Anfragen, die auf diesen Server synchronisiert sind; ändernde Methoden sind `suspend` und gehen an den Microservice.

## Einstieg

```kotlin
import dev.slne.surf.core.api.friends.SurfFriendsApi   // oder SurfCoreApi.friends

val player = SurfCoreApi.player(uuid)                   // FriendsCapability
player.friendships.forEach { println(it.friend.uuid) }
```

## SurfFriendsApi

```kotlin
fun receivedFriendRequests(uuid: UUID): ObjectSet<FriendRequest>
fun sentFriendRequests(uuid: UUID): ObjectSet<FriendRequest>
fun friendships(uuid: UUID): ObjectSet<Friendship>
fun onlineFriendUuids(uuid: UUID): ObjectSet<UUID>

suspend fun sendFriendRequest(uuid: UUID, target: UUID): FriendRequestCreateResult
suspend fun revokeFriendRequest(uuid: UUID, target: UUID): FriendRequestRemoveResult
suspend fun acceptFriendRequest(uuid: UUID, sender: UUID): FriendRequestStateResult
suspend fun declineFriendRequest(uuid: UUID, sender: UUID): FriendRequestStateResult
suspend fun removeFriendship(uuid: UUID, friend: UUID): FriendshipRemoveResult

fun hasSentFriendRequest(uuid: UUID, target: UUID): Boolean
fun hasReceivedFriendRequest(uuid: UUID, sender: UUID): Boolean
fun findFriendship(uuid: UUID, friend: UUID): Friendship?
fun hasFriendship(uuid: UUID, friend: UUID): Boolean

fun friendNotificationsEnabled(uuid: UUID): Boolean
fun friendSoundsEnabled(uuid: UUID): Boolean
fun friendRequestNotificationsEnabled(uuid: UUID): Boolean
```

Die zurückgegebenen Sets sind nicht veränderbar. Die `FriendsCapability` bietet dieselben Methoden ohne den ersten `uuid`-Parameter; die Abfragen ohne Parameter sind dort Eigenschaften (`player.friendships`, `player.onlineFriendUuids`, …), siehe [SurfPlayer](../surf-player.md#friendscapability).

### Typen

| Typ | Felder |
| --- | --- |
| `FriendRequest` | `senderUuid`, `targetUuid`, `createdAt`; `sender`, `target` als `SurfPlayer` |
| `Friendship` | `playerUuid`, `friendUuid`, `createdAt`; `player`, `friend` als `SurfPlayer` (aus Sicht von `player`) |

## Ergebnisse

| Result | Fälle |
| --- | --- |
| `FriendRequestCreateResult` | `Success(friendRequest)`, `AlreadySentFriendRequest`, `AlreadyFriends`, `AlreadyReceivedFriendRequest`, `OnCooldown(remaining)`, `Blocked`, `RequestsDisabled` |
| `FriendRequestRemoveResult` | `Success`, `NotSentFriendRequest` |
| `FriendRequestStateResult` | `Success`, `NoFriendRequest` |
| `FriendshipRemoveResult` | `Success`, `NotFriends` |

- `OnCooldown`: Das Ziel hat eine frühere Anfrage abgelehnt oder der Absender hat sie zurückgezogen; `remaining` ist die verbleibende Wartezeit.
- `Blocked`: Einer der beiden ignoriert den anderen. Bewusst ohne Details, damit der Absender das nicht von anderen Gründen unterscheiden kann.
- `RequestsDisabled`: Das Ziel hat `SettingKeys.FRIEND_REQUESTS` ausgeschaltet.

## Events

Die Freunde-API hat keine Events.

## Beispiel

```kotlin
val player = SurfCoreApi.player(uuid)

when (val result = player.sendFriendRequest(targetUuid)) {
    is FriendRequestCreateResult.Success -> player.sendText { text("Anfrage gesendet.") }
    is FriendRequestCreateResult.OnCooldown -> player.sendText { error("Versuche es in ${result.remaining} erneut.") }
    is FriendRequestCreateResult.AlreadyFriends -> player.sendText { error("Ihr seid schon befreundet.") }
    else -> player.sendText { error("Die Anfrage konnte nicht gesendet werden.") }
}

val online = player.onlineFriendUuids.size
```

## Externe Links

* [GitHub – Freunde-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/friends)
