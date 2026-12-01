---
description: >-
  Lobby, Standort im Netzwerk, Account-Verknüpfung und Premium-Status.
icon: network-wired
---

# Netzwerk und Konto

## Lobby und Standort (Paper, Minestom)

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/hub` | – | `surf.core.command.hub` | Schickt dich auf einen Lobby-Server. Aliase: `/lobby`, `/l`. |
| `/whereami` | – | `surf.core.command.whereami` | Zeigt, auf welchem Server und Proxy du gerade bist. |

* `/hub` versucht die Server der Kategorie `lobby` der Reihe nach, den mit den wenigsten Spielern zuerst, bis dich einer annimmt. Läuft der Server ohne Proxy (Standalone), meldet der Befehl nur, dass dafür ein Proxy nötig ist.
* `/whereami` zeigt deinen Namen, die Uhrzeit, Server und Proxy. Ein Klick auf deinen Namen kopiert deine UUID, ein Klick auf die Uhrzeit den Zeitstempel in Millisekunden. Das ist praktisch für Fehlermeldungen an das Team.
* Spieler mit `surf.core.whereamijoin` bekommen die `/whereami`-Ausgabe bei jedem Join.

## Account-Verknüpfung (Velocity)

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/link` | – | `surf.core.command.link` | Zeigt den Link zur Seite, auf der du deinen Account verknüpfst. Ein Klick öffnet die Seite. |
| `/link` | `<code>` | `surf.core.command.link` | Bestätigt eine Verknüpfung mit dem Code von dieser Seite. |
| `/unlink` | – | `surf.core.command.unlink` | Hebt die Verknüpfung deines Minecraft-Accounts auf. |

* Verknüpft werden Discord- und Twitch-Accounts mit deinem Minecraft-Account.
* Ist kein Account verknüpft, bricht `/unlink` mit einer Meldung ab. Nach `/unlink` werden deine Discord-Rollen entfernt.
* Die Adresse der Verknüpfungsseite steht in der Konfiguration des Features `connection`.

## Premium (Velocity)

| Befehl | Argumente | Permission | Beschreibung |
|---|---|---|---|
| `/premium` | – | `surf.core.command.premium` | Zeigt, ob deine Premium- und Prioritäts-Vorteile aktiv sind und wie lange noch, mit Link zum Shop. |
| `/premium` | `<player>` | `surf.core.team.premium.others` | **Team:** Zeigt dasselbe für einen anderen Spieler. |

* Die Laufzeit ist „dauerhaft“, eine Restdauer oder „nicht aktiv“. Grundlage sind die LuckPerms-Gruppen, die in der Konfiguration des Features `premium` stehen.
* Ein Klick auf den Shop-Link öffnet die Shop-Seite.

{% hint style="info" %}
`/link`, `/unlink` und `/premium` laufen auf dem Proxy. Paper und Minestom registrieren keine Befehle mit diesen Namen, deshalb erreichen sie im Spiel immer den Proxy.
{% endhint %}
