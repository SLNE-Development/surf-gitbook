---
description: >-
  SettingKeys enthält alle eingebauten Einstellungsschlüssel von surf-core.
icon: list
---

# SettingKeys

Das Objekt `SettingKeys` (`dev.slne.surf.core.api.settings.setting.SettingKeys`) enthält alle [`SettingKey`](setting-key.md)-Instanzen von surf-core mit Namen und Standardwert. surf-core registriert sie beim Start selbst.

## Chat

| Konstante | Key | Typ | Standard | Beschreibung |
| --- | --- | --- | --- | --- |
| `CHAT_PINGS` | `chat:pings` | `Boolean` | `true` | Spieler kann im Chat angepingt werden |
| `CHAT_DEATH_MESSAGES` | `chat:death-messages` | `Boolean` | `true` | Todesnachrichten werden im Chat angezeigt |
| `CHAT_ADVANCEMENT_MESSAGES` | `chat:advancement-messages` | `AdvancementMessageVisibility` | `ALL` | Welche Fortschrittsnachrichten angezeigt werden (`ALL`, `OWN`, `NONE`) |
| `DIRECT_MESSAGES` | `chat:direct-messages` | `Boolean` | `true` | Direktnachrichten erlaubt |
| `CONNECTION_MESSAGES` | `chat:connection-messages` | `Boolean` | `true` | Beitritts- und Verlassensnachrichten werden angezeigt |

`AdvancementMessageVisibility.shows(ownAdvancement: Boolean)` sagt, ob ein Betrachter mit diesem Wert eine Fortschrittsnachricht sieht.

## Lobby

| Konstante | Key | Typ | Standard | Beschreibung |
| --- | --- | --- | --- | --- |
| `LOBBY_SCROLL_SOUND` | `lobby:scroll-sound` | `Boolean` | `false` | Scroll-Sound in der Lobby; surf-core registriert den Key, wertet ihn aber selbst nicht aus |

## Clan

| Konstante | Key | Typ | Standard | Beschreibung |
| --- | --- | --- | --- | --- |
| `CLAN_INVITES` | `clan:invites` | `Boolean` | `true` | Clan-Einladungen werden empfangen |
| `CLAN_CHAT_MESSAGES` | `clan:chat-messages` | `Boolean` | `true` | Clan-Chat-Nachrichten werden angezeigt |

## Freunde

| Konstante | Key | Typ | Standard | Beschreibung |
| --- | --- | --- | --- | --- |
| `FRIEND_REQUESTS` | `friend:requests` | `Boolean` | `true` | Spieler nimmt Freundschaftsanfragen an (vom Microservice durchgesetzt) |
| `FRIEND_REQUEST_NOTIFICATIONS` | `friend:request-notifications` | `Boolean` | `true` | Benachrichtigung bei eingehenden Freundschaftsanfragen |
| `FRIEND_NOTIFICATIONS` | `friend:notifications` | `Boolean` | `true` | Benachrichtigung, wenn Freunde beitreten oder gehen |
| `FRIEND_SOUNDS` | `friend:sounds` | `Boolean` | `true` | Ton zu Freund-Benachrichtigungen |

## Nametag

| Konstante | Key | Typ | Standard | Beschreibung |
| --- | --- | --- | --- | --- |
| `SHOW_NAMETAGS` | `nametag:show-nametags` | `Boolean` | `true` | Nametags anderer Spieler werden angezeigt |

## Queue

| Konstante | Key | Typ | Standard | Beschreibung |
| --- | --- | --- | --- | --- |
| `AUTO_QUEUE_AFTER_RECONNECT` | `queue:auto-queue-after-reconnect` | `Boolean` | `true` | Spieler wird nach einem Reconnect automatisch wieder in die Queue gestellt |

## Sprache

| Konstante | Key | Typ | Standard | Beschreibung |
| --- | --- | --- | --- | --- |
| `LANGUAGE_OVERRIDE` | `language:override` | `LanguageOverride` | `AUTO` | Sprache der surf-core-Texte: `AUTO` folgt der Client-Sprache (Deutsch für jede deutsche Locale, sonst Englisch), `DE`, `EN` |

## Verwendung

```kotlin
import dev.slne.surf.core.api.SurfCoreApi
import dev.slne.surf.core.api.settings.SurfSettingsApi
import dev.slne.surf.core.api.settings.setting.SettingKeys

// Wert über den Spieler (SettingsCapability)
val showPings: Boolean = SurfCoreApi.player(uuid).setting(SettingKeys.CHAT_PINGS)

// Dasselbe über die API
val showPings2: Boolean = SurfSettingsApi.getSettingValue(uuid, SettingKeys.CHAT_PINGS)
```

{% hint style="warning" %}
Lege keine eigenen Keys mit denselben Namen wie die eingebauten an. Einstellungen werden über ihren Namen gespeichert; zwei Keys mit demselben Namen teilen sich den Wert.
{% endhint %}

## Externe Links

* [GitHub – SettingKeys.kt](https://github.com/SLNE-Development/surf-player/blob/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/settings/setting/SettingKeys.kt)
