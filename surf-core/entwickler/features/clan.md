---
description: >-
  Die Clan-API von surf-core: Clans finden, gründen und verwalten, Mitglieder,
  Einladungen und Listener.
icon: people-group
---

# Clans

Das Feature `clan` verwaltet Clans, ihre Mitglieder und Einladungen. Die Daten liegen beim Microservice. Die API liegt im Paket `dev.slne.surf.core.api.clan` und läuft auf **Paper, Minestom und Velocity**. Das Feature braucht `settings` und `chat` auf demselben Server (sofern die Plattform sie hostet).

## Einstieg

```kotlin
import dev.slne.surf.core.api.clan.SurfClanApi   // oder SurfCoreApi.clans

val clan = SurfClanApi.findClanByTag("WAR")
val own = SurfCoreApi.player(uuid).clan()        // ClanCapability
```

## SurfClanApi

```kotlin
suspend fun findClanByPlayer(uuid: UUID): Clan?
suspend fun findClanByUuid(clanUuid: UUID): Clan?
suspend fun findClanByTag(tag: String): Clan?
suspend fun findClanMember(uuid: UUID): ClanMember?
suspend fun findClanMemberByName(name: String): ClanMember?
suspend fun findClanInvites(uuid: UUID): List<ClanInvite>
suspend fun findClanInvite(uuid: UUID, clanName: String): ClanInvite?

fun validateClanNameAndTag(name: String, tag: String): ClanValidationResult
suspend fun createClan(owner: UUID, name: String, tag: String, additional: ClanCreateBuilder.() -> Unit = {}): ClanCreationResult

fun registerListener(listener: ClanListener)
fun unregisterListener(listener: ClanListener)
fun registerListener(listener: ClanMemberListener)
fun unregisterListener(listener: ClanMemberListener)
```

### ClanCapability

```kotlin
suspend fun clan(): Clan?
suspend fun clanMember(): ClanMember?
suspend fun clanInvites(): List<ClanInvite>
suspend fun clanInvite(clanName: String): ClanInvite?
suspend fun createClan(name: String, tag: String, additional: ClanCreateBuilder.() -> Unit = {}): ClanCreationResult
```

## Clan

`Clan` erweitert die nur lesende Sicht `ClanView`:

| `ClanView` | Beschreibung |
| --- | --- |
| `uuid`, `name`, `tag`, `createdByUuid` | Stammdaten |
| `description`, `discordInvite`, `clanTagColor` | optionale Angaben |
| `members`, `activeMemberCount` | Mitglieder |
| `createdAt`, `updatedAt` | Zeitstempel |
| `isMember(uuid)`, `getMember(uuid)`, `hasMemberPermission(uuid, permission)` | Mitgliedschaft prüfen |
| `getRichClanTag()`, `renderClanTag(minSize = 0)` | Clan-Tag als `Component` |
| `broadcast(message)` | Nachricht an die Mitglieder |
| `suspend getPendingInvites()` | offene Einladungen |

Ändernde Methoden von `Clan` (alle `suspend`):

```kotlin
suspend fun setDescription(description: String?)
suspend fun setDiscordInvite(discordInvite: String?)
suspend fun changeClanTagColor(update: ClanTagColorUpdate)   // oder changeClanTagColor { foreground(…); resetShadow() }
suspend fun invite(invitee: UUID, invitedBy: UUID): ClanInviteResult
suspend fun revokeInvite(uuid: UUID): Boolean
suspend fun addMember(uuid: UUID, role: ClanMemberRole, addedBy: UUID?): ClanMemberAddResult
suspend fun removeMember(uuid: UUID): Boolean
suspend fun delete(): Boolean
fun view(): ClanView
```

Konstanten in `Clan.Companion`: Name 3–16 Zeichen (`MIN_NAME_LENGTH`, `MAX_NAME_LENGTH`), Tag 3–4 Zeichen (`MIN_TAG_LENGTH`, `MAX_TAG_LENGTH`), `INACTIVE_AFTER` = 90 Tage, `DISCORD_LINK_REQUIRED_MEMBERS` = 30.

### Mitglieder und Rollen

`ClanMember` (`uuid`, `role`, `addedBy`, `lastActiveAt`, `isActive`) hat `suspend fun changeRole(role: ClanMemberRole): Boolean`.

| `ClanMemberRole` | Rechte (`ClanPermission`) |
| --- | --- |
| `MEMBER` | – |
| `OFFICER` | `INVITE`, `KICK` |
| `LEADER` | `INVITE`, `KICK`, `DEMOTE`, `PROMOTE`, `DISCORD` |
| `OWNER` | alle, zusätzlich `DISBAND` und `OPTIONS_TAG_COLOR` |

`nextRole()`/`previousRole()` befördern bzw. degradieren zwischen `MEMBER`, `OFFICER` und `LEADER`; `OWNER` bleibt unverändert.

### Einladungen

`ClanInvite` (`invited`, `invitedBy`, `createdAt`) hat `suspend fun accept(): ClanInviteAcceptResult` und `suspend fun revoke(): Boolean`.

## Ergebnisse

| Result | Fälle |
| --- | --- |
| `ClanCreationResult` | `Success(clan)`, `InvalidTagOrName(reason)`, `OwnerIsAlreadyInClan`, `ClanAlreadyExists`, `ClanTagAlreadyExists`, `ClanNameAlreadyExists` |
| `ClanValidationResult` | `Valid`, `NameOutOfRange(min, max)`, `TagOutOfRange(min, max)`, `InvalidTagCharacters(characters)`, `TagViolation` |
| `ClanInviteResult` | `Success(invite)`, `AlreadyInvited`, `AlreadyInClan`, `InvitationsDisabled` |
| `ClanInviteAcceptResult` | `Accepted(clan)`, `AlreadyInClan`, `InviteNotFound` |
| `ClanMemberAddResult` | `Success(member)`, `AlreadyMember` |

`InvitationsDisabled`: Der Spieler hat die Einstellung `SettingKeys.CLAN_INVITES` ausgeschaltet.

## Listener

| Listener | Methode |
| --- | --- |
| `ClanCreatedListener` | `onClanCreated(clan: Clan)` |
| `ClanDeletedListener` | `onClanDeleted(clan: ClanView)` |
| `ClanUpdatedListener` | `onClanUpdated(clan: Clan)` (nicht bei Mitgliederänderungen) |
| `ClanUpdateMemberListener` | `onClanMemberUpdated(clan: Clan, memberUuid: UUID, added: Boolean)` |
| `ClanMemberChangedRoleListener` | `onClanMemberChangedRole(member: ClanMember, newRole: ClanMemberRole)` |

Alle sind `fun interface`s und werden nach der jeweiligen Änderung aufgerufen.

## Beispiel

```kotlin
val player = SurfCoreApi.player(uuid)

when (val result = player.createClan(name = "Warriors", tag = "WAR") { description("Für Krieger") }) {
    is ClanCreationResult.Success -> result.clan.invite(invitee = friendUuid, invitedBy = uuid)
    is ClanCreationResult.InvalidTagOrName -> player.sendText { error("Ungültiger Name oder Tag.") }
    else -> player.sendText { error("Der Clan konnte nicht gegründet werden.") }
}

SurfClanApi.registerListener(ClanCreatedListener { clan -> logger.info("${clan.name} wurde gegründet") })
```

## Externe Links

* [GitHub – Clan-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/clan)
