---
icon: bolt
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
metaLinks:
  alternates:
    - /broken/spaces/yE16Xb3IemPxJWydtPOj/pages/7FvWQMF0kTK7HGhlQfmo
---

# Installation

Um surf-api nutzen zu können, brauchst du zunächst ein Multi-Module Project oder ein Single Module Project mit Gradle als Build-Tool. Füge in der `gradle.properties` Datei deines Projektes diese Zeilen hinzu. Wenn die Datei noch nicht existiert, erstelle sie im Root Verzeichnis deines Projektes.

```properties
kotlin.code.style=official
kotlin.stdlib.default.dependency=false
org.gradle.parallel=true
version=1.0.0-SNAPSHOT
```

## Einzelnes Modul

Wenn du in einem Single-Module-Project surf-api nutzen möchtest, sollte deine Ordnerstruktur vorerst so aussehen:

```
└── my-project/
    ├── src/main
    ├── .gitignore
    ├── gradle.properties
    ├── build.gradle.kts
    └── settings.gradle.kts
```

Füge anschließend in deiner `settings.gradle.kts` Datei die Abhängigkeit für surf-api hinzu:

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven("https://reposilite.slne.dev/releases/") { name = "maven-public" }
    }
}

plugins {
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
    id("dev.slne.surf.api.gradle.settings") version "+"
}
```

In deiner `build.gradle.kts`, kannst du nun mit folgendem Codeblock direkt die Version aus deiner `gradle.properties` verwenden.

```kts
plugins {
    id("dev.slne.surf.api.gradle.core") version "+"
}

group = "dev.slne.surf.example"
version = findProperty("version") as String
```

Die neuste surf-api Version findest du hier [Surf Maven](https://repo.slne.dev/#browse/browse:maven-public:dev%2Fslne%2Fsurf%2Fsurf-api-gradle-plugin). Mit `"+"` als Version, wie in den Beispielen oben, nutzt Gradle automatisch die neuste Version. surf-api wird nicht mehr nach der Minecraft-Version versioniert, siehe [Versionsformat](versioning.md).

{% hint style="warning" %}
Bitte beachte, dass nur die neuste surf-api Version unterstützt wird.
{% endhint %}

## Mehrere Module

Wenn du in einem Multi-Module-Project surf-api nutzen möchtest, sollte deine Ordner Struktur vorerst so aussehen:

```
└── root-folder/
    ├── api/
    │   ├── src/main
    │   └── build.gradle.kts
    ├── core/
    │   ├── src/main
    │   └── build.gradle.kts
    ├── paper-plugin/
    │   ├── src/main
    │   └── build.gradle.kts
    ├── velocity-plugin/
    │   ├── src/main
    │   └── build.gradle.kts
    ├── .gitignore
    ├── gradle.properties
    ├── build.gradle.kts
    └── settings.gradle.kts
```

Als erstes fügst du in deiner `settings.gradle.kts` die Abhängigkeit zu surf-api hinzu.

```kts
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven("https://reposilite.slne.dev/releases/") { name = "maven-public" }
    }
}

plugins {
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
    id("dev.slne.surf.api.gradle.settings") version "+"
}
```

Füge anschließend in der `build.gradle.kts` Datei im Hauptverzeichnis deines Projektes die Abhängigkeit für surf-api hinzu:

```kotlin
buildscript {
    repositories {
        gradlePluginPortal()
        maven("https://reposilite.slne.dev/releases")
    }
    dependencies {
        classpath("dev.slne.surf:surf-api-gradle-plugin:+")
    }
}

allprojects {
    group = "dev.slne.surf.example"
    version = findProperty("version") as String
}
```

{% hint style="warning" %}
Bitte beachte, dass nur die neuste surf-api Version unterstützt wird.
{% endhint %}

## Modul einrichten

Füge anschließend in deiner `build.gradle.kts` Datei des entsprechenden Moduls das surf-api Plugin hinzu, welches zu deinem Projekt passt. Hier findest du ein Beispiel für ein Paper Projekt:

```kotlin
plugins {
    id("dev.slne.surf.api.gradle.paper-plugin")
}

surfPaperPluginApi {
    mainClass("dev.slne.surf.example.PaperMain")
    authors.addAll("red", "example")
    foliaSupported(true) // Nur wenn Folia unterstützt wird

    generateLibraryLoader(false)
}
```

Verfügbare Plattformen:

```kotlin
plugins {
    id("dev.slne.surf.api.gradle.core") // for core modules (applies kotlin and other plugins, adds surf-core-api compileOnly dependency)
}

plugins {
  id("dev.slne.surf.api.gradle.paper-plugin") // for paper plugin modules (all core features, adds paper-api dependency, generation of paper-plugin.yml and runServer configuration)
}

plugins {
  id("dev.slne.surf.api.gradle.paper-raw") // for paper plugin modules (all core features, adds paper-api dependency, NO generation of paper-plugin.yml nor runServer configuration)
}

plugins {
  id("dev.slne.surf.api.gradle.standalone") //  for standalone modules (all core features, adds surf-core-api dependency, shades surf-api-standalone)
}

plugins {
  id("dev.slne.surf.api.gradle.velocity") // for velocity modules (all core features, adds velocity-api dependency)
}

```

```kotlin
plugins {
  id("dev.slne.surf.api.gradle.minestom") // for minestom plugin modules (all core features, generates minestom-plugin.json from minestomPluginFile { })
}

plugins {
  id("dev.slne.surf.api.gradle.minestom-server") // for the minestom server application (bootstraps the server jar, mixins and downloaded libraries)
}

plugins {
  id("dev.slne.surf.api.gradle.minestom-relocations") // only applies the minestom relocations to an existing Shadow JAR, e.g. when merging multiple Surf Minestom plugins into one executable JAR
}
```

## Einstellungen pro Plattform

Jedes Plugin legt eine Extension an, über die du das Modul konfigurierst. Der Name der Extension ergibt sich aus der Plattform:

| Plugin-ID (`dev.slne.surf.api.gradle.…`) | Extension               |
| ---------------------------------------- | ----------------------- |
| `core`                                   | `surfCoreApi`           |
| `paper-plugin`                           | `surfPaperPluginApi`    |
| `paper-raw`                              | `surfRawPaperApi`       |
| `velocity`                               | `surfVelocityApi`       |
| `standalone`                             | `surfStandaloneApi`     |
| `minestom`                               | `surfMinestomApi`       |
| `minestom-server`                        | `surfMinestomServerApi` |

Für Minestom-Plugins wird zusätzlich über `minestomPluginFile { }` die `minestom-plugin.json` erzeugt. Ohne eigene Angabe nutzt `authors` den Standardwert `SLNE Development`.
