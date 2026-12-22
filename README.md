# mindustry-publish

[![Xpdustry latest](https://maven.xpdustry.com/api/badge/latest/mindustry/com/github/Anuken/Mindustry/core?color=008080&name=Latest)](https://maven.xpdustry.com/#/mindustry/com/github/Anuken/Mindustry/core)
[![Mindustry 7.0 | 8.0](https://img.shields.io/badge/Mindustry-7.0%20%7C%208.0-008080)](https://github.com/Anuken/Mindustry/releases)

## Description

Jitpack is a great tool. It allows you to distribute your project without the need to setup publishing to maven central.
All you need to do is creating a very small yaml file in your project and Jitpack will build and publish for any tag or commit.

For Mindustry, it was great, until the git repository of Mindustry grew past 2GB. Jitpacks now always fails to process Mindustry.
Fortunatly, **mindustry-publish** solves this.

| Supported versions |
| :--- |
| v160, v160.1, v160.2, v160.3, v160.4, v160.5, v160.6, v160.7, v160.8, v160.9 |
| v159, v159.1, v159.2, v159.3, v159.5, v159.6, v159.7 |
| v158, v158.1 |
| v157, v157.1, v157.2, v157.3 |
| v156, v156.1, v156.2 |
| v155, v155.1, v155.2, v155.3, v155.4 |
| v154, v154.2, v154.3 |
| v153 |
| v152, v152.1, v152.2 |
| v151, v151.1 |
| v150, v150.1 |
| v149 |
| v148 |
| v147 |
| v146 |
| v145 |

## How does it work ?

We simply compile Mindustry, Arc and Rhino ourselves with a Github Action,
since they don't have tight restrictions like Jitpack.
Then the resulting artifacts are uploaded to our S3 server.
And finally, served by our [maven repository](https://maven.xpdustry.com/#/mindustry).

## How to use it ?

Our maven repository provide all the necessary dependencies for compiling Mindustry mods and plugins.

Update your repository declaration block in your build script to look like this:

```groovy
// Groovy
repositories {
    mavenCentral()
    maven { url = uri("https://maven.xpdustry.com/mindustry") }
    // maven { url = uri("https://jitpack.io") }
}
```

```kt
// Kotlin
repositories {
    mavenCentral()
    maven("https://maven.xpdustry.com/mindustry")
    // maven("https://jitpack.io")
}
```

That's it! And no need to modify your dependency declarations:

```groovy
// Groovy
dependencies {
    implementation "com.github.Anuken.Mindustry:core:v154"
    // implementation "com.github.Anuken.Mindustry:server:v154"
}
```

```kt
// Kotlin
dependencies {
    implementation("com.github.Anuken.Mindustry:core:v154")
    // implementation("com.github.Anuken.Mindustry:server:v154")
}
```

> [!Note]
> 
> The Maven repository does not provide any other library rewritten by Anuke apart Rhino.
> Thus if you want to use [Anuken's steamworks4j](https://github.com/Anuken/steamworks4j), you will have to comeback to Jitpack.

> Also check out [MindustryRepo](https://github.com/Zelaux/MindustryRepo).
