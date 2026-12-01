---
description: >-
  Die Chat-API von surf-core: Chat-Prozessoren, Nachrichtenverlauf und
  Ignore-Listen. Die ausführliche Doku liegt im Space surf-chat.
icon: comments
---

# Chat

Das Feature `chat` verarbeitet den Chat auf **Paper** und **Minestom** (nicht auf Velocity): globale Nachrichten, Team-Chat, Direktnachrichten, Ignore-Listen, Nachrichtenverlauf und KI-Moderation. Es braucht das Feature `settings` auf demselben Server.

{% hint style="info" %}
Die ausführliche Dokumentation der Chat-API steht im Space [surf-chat](../../../surf-chat/README.md). Diese Seite fasst nur den Einstieg zusammen.
{% endhint %}

## Einstieg

```kotlin
import dev.slne.surf.core.api.chat.SurfChatApi   // oder SurfCoreApi.chat
```

Spielerbezogen über die `ChatCapability` von [`SurfPlayer`](../surf-player.md):

```kotlin
val player = SurfCoreApi.player(uuid)
player.cachedIgnoreList   // Ignore-Liste aus dem Cache dieses Servers
player.ignoreList()       // lädt und cacht sie (suspend)
```

## Wichtigste Methoden

```kotlin
fun registerChatProcessor(processor: PreChatProcessor)    // vor dem Zustellen, sortiert nach order
fun registerChatProcessor(processor: PostChatProcessor)   // nach dem Zustellen
fun registerMessageRedirector(redirector: MessageRedirector)

fun cachedIgnoreList(uuid: UUID): List<IgnoreListEntry>
suspend fun ignoreList(uuid: UUID): List<IgnoreListEntry>

suspend fun lookupHistory(filter: HistoryFilter): ObjectList<HistoryEntry>   // kann TimeoutCancellationException werfen
suspend fun logMessage(data: MessageData)
fun deleteMessage(signature: SignedMessage.Signature)                       // auf diesem Server
suspend fun deleteRemoteMessage(deleter: UUID?, messageData: MessageData)  // auf allen Servern

suspend fun sendSignedMessage(senderUuid: UUID, targetUuid: UUID, signedMessage: SignedMessage, contentComponent: Component)
suspend fun passAutoMod(messageData: MessageData)
```

| Thema | Seite in surf-chat |
| --- | --- |
| `SurfChatApi` im Detail | [SurfChatApi](../../../surf-chat/grundlagen/surf-chat-api.md) |
| `MessageData`, `MessageType`, `MessageContext` | [Nachrichten](../../../surf-chat/grundlagen/nachrichten.md) |
| `MessageValidationResult`, `MessageValidationError` | [Nachrichtenvalidierung](../../../surf-chat/grundlagen/nachrichtenvalidierung.md) |
| `PreChatProcessor`, `PostChatProcessor` | [Chat-Prozessoren](../../../surf-chat/funktionen/chat-processors.md) |
| `MessageRedirector` | [Message Redirector](../../../surf-chat/funktionen/message-redirector.md) |
| `HistoryFilter`, `HistoryEntry` | [Nachrichtenverlauf](../../../surf-chat/funktionen/nachrichtenverlauf.md) |
| `IgnoreListEntry` | [Ignore-Liste](../../../surf-chat/funktionen/ignorieren.md) |

## Events

Die Chat-API hat keine Events. Eingriffe in den Chat laufen über die Prozessoren.

## Beispiel

```kotlin
SurfChatApi.registerChatProcessor(object : PreChatProcessor {
    override val order = 100

    override fun process(context: MessageContext): MessageContext {
        if (context.messageData.plainMessage.contains("verboten")) context.cancel()
        return context
    }
})
```

## Externe Links

* [GitHub – Chat-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/chat)
