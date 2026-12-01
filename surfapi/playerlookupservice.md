---
description: >-
  Der PlayerLookupService ist auf allen Platformen verfügbar und hilft dabei,
  Minecraft Namen oder UUIDs herrauszufinden.
icon: user
---

# PlayerLookupService

Er bietet einen stabilen Zugriff auf die Mojang Api, die Minecraft Services und die Minetools Api. Die Ergebnisse werden für 15 Minuten gespeichert um schnellen Zugriff zu bieten.

**Spielername von UUID abrufen**

<pre class="language-kotlin"><code class="lang-kotlin">import dev.slne.surf.api.core.service.PlayerLookupService

<strong>val playerName: String? = PlayerLookupService.getUsername(playerUuid)
</strong></code></pre>

**UUID von Spielername abrufen**

<pre class="language-kotlin"><code class="lang-kotlin">import dev.slne.surf.api.core.service.PlayerLookupService
import java.util.UUID

<strong>val playerUuid: UUID? = PlayerLookupService.getUuid(playerName)
</strong></code></pre>

{% hint style="danger" %}
Beachte, dass `getUsername` und `getUuid` `suspend`-Funktionen sind und daher aus einer Coroutine heraus aufgerufen werden müssen. Mit `getCacheStats()` kannst du die Trefferquote des Caches abfragen.
{% endhint %}
