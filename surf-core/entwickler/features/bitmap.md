---
description: >-
  Die Bitmap-Funktionen von surf-core rendern Text und Spielerköpfe als
  Komponenten aus Bitmap-Glyphen.
icon: font
---

# Bitmap

Das Paket `dev.slne.surf.core.api.bitmap` enthält Funktionen, die Text in Bitmap-Schrift und Spielerköpfe als Pixelzeilen rendern. Die Ausgabe sind Adventure-Komponenten aus speziellen Glyphen; sie werden nur mit dem passenden Ressourcenpaket korrekt angezeigt. Das Feature `bitmap` (Befehle unter `/surfcore bitmap`) läuft auf **Paper** und **Minestom**; die API besteht aus Objekten und Top-Level-Funktionen ohne `Surf…Api`-Einstiegspunkt und ohne Capability.

## Text

```kotlin
object BitmapProvider {
    fun translateToComponent(
        input: String,
        foregroundColor: TextColor,
        backgroundColor: TextColor,
        shadowColor: ShadowColor = ShadowColor.none(),
        affixAmount: Int = 2,
    ): Component
}
```

Wandelt `input` (wird kleingeschrieben) in Bitmap-Glyphen mit Vorder- und Hintergrundfarbe um. `affixAmount` ist die Zahl der Hintergrund-Zeichen links und rechts als Rand. Unbekannte Zeichen werden durch ein Ersatzzeichen dargestellt.

Farben aus Texteingaben (z. B. Befehlsargumenten) parsen die Funktionen `parseForegroundColor(input)`, `parseBackgroundColor(input)` und `parseShadowColor(input)` in `dev.slne.surf.core.api.bitmap.provider`.

## Köpfe

```kotlin
suspend fun getHeadRowsByUuid(uuid: UUID, scale: Int = 1): List<Component>
suspend fun renderHead(base64Texture: String, scale: Int = 1): List<Component>
fun composeHead(rows: List<Component>, text: List<Component> = listOf()): Component
```

`getHeadRowsByUuid` und `renderHead` liefern den Kopf (beide Skin-Ebenen übereinander) als 8 Zeilen, `scale` vergrößert jedes Pixel. `composeHead` setzt die Zeilen untereinander und hängt an jede Zeile optional einen Text an. Beide `suspend`-Funktionen laden den Skin aus dem Netz.

## Events

Die Bitmap-Funktionen haben keine Events.

## Beispiel

```kotlin
val title = BitmapProvider.translateToComponent(
    "Survival",
    foregroundColor = NamedTextColor.WHITE,
    backgroundColor = TextColor.fromHexString("#39434f")!!,
)

val head = composeHead(
    getHeadRowsByUuid(uuid),
    text = listOf(Component.text("  Steve"), Component.text("  Level 12")),
)
player.sendMessage(head)
```

## Externe Links

* [GitHub – Bitmap-API](https://github.com/SLNE-Development/surf-player/tree/feat/surf-core/api/common/src/main/kotlin/dev/slne/surf/core/api/bitmap)
