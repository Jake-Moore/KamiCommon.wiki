# Getting Started with KamiCommon v5 🚀

KamiCommon is a Spigot/Paper library and a set of standalone Java utilities: commands, menus, item
building, configuration, cross-version NMS access, Redis, RabbitMQ and MySQL.

It runs on **Minecraft 1.8.8 through 26.2** from a single artifact, and every module targets **Java 8**.
See [Java Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Java-Versions) for the one exception.

## 1. Add the repository

#### Gradle (kotlin) [build.gradle.kts]
```kotlin
maven {
    name = "luxiousPublic"
    url = uri("https://repo.luxiouslabs.net/repository/maven-public/")
}
```

#### Gradle (groovy) [build.gradle]
```groovy
maven {
  name "luxiousPublic"
  url "https://repo.luxiouslabs.net/repository/maven-public/"
}
```

#### Maven [pom.xml]
```xml
<repository>
  <id>luxious-public</id>
  <name>Luxious Repository</name>
  <url>https://repo.luxiouslabs.net/repository/maven-public/</url>
</repository>
```

## 2. Pick a module

All six modules are published under the group `com.kamikazejam.kamicommon`. Which one you want depends
on what you are building and whether you intend to shade.

| I am building… | use | notes |
|---|---|---|
| a Spigot plugin, shading a **smaller** set into my jar | **`spigot-utils`** | roughly 400 KB. You relocate its transitives yourself |
| a Spigot plugin, where the **KamiCommon plugin is on the server** | **`spigot-jar`** | scope it `provided` / `compileOnly` and add `depend: [KamiCommon]` to your `plugin.yml` |
| a Spigot plugin, shading the **whole toolkit** into my jar | **`spigot-jar`** | everything in one dependency, already relocated. Larger, and you take all of it |
| a standalone Java app needing config, Redis, RabbitMQ or MySQL | **`standalone-jar`** | pulls in `shared-jar` |
| a standalone Java app needing only config and utilities | **`standalone-utils`** | no database or messaging dependencies |
| a library shared between a plugin and a backend | **`shared-utils`** | the common base with no Spigot and no heavy dependencies |

`shared-jar` is the database and messaging layer, and is normally reached transitively rather than
declared directly.

**All three Spigot options are supported**, and each obliges you to do something different at runtime.
Read [Modules and Shading](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Modules-and-Shading) before
choosing.

## 3. Add the dependency

Replace `{MODULE}` with your choice above and `{VERSION}` with the version shown at the top of the
[README](https://github.com/Jake-Moore/KamiCommon).

#### Gradle (kotlin) [build.gradle.kts]
```kotlin
implementation("com.kamikazejam.kamicommon:{MODULE}:{VERSION}")
```

#### Gradle (groovy) [build.gradle]
```groovy
implementation "com.kamikazejam.kamicommon:{MODULE}:{VERSION}"
```

#### Maven [pom.xml]
```xml
<dependency>
  <groupId>com.kamikazejam.kamicommon</groupId>
  <artifactId>{MODULE}</artifactId>
  <version>{VERSION}</version>
  <scope>provided</scope> <!-- set to `compile` if shading a util or standalone jar -->
</dependency>
```

### Version format

Only three shapes are published, and anything else is skipped by the release pipeline:

- `5.0.0`, a release, from `maven-releases`
- `5.0.0-alpha.NN`, a pre-release, also from `maven-releases`
- anything ending `-SNAPSHOT`, from `maven-snapshots`

If you are on a pre-release, use `5.0.0-alpha.40` or later. Earlier alphas declare a Java version above
8 in their Gradle metadata, so a Gradle consumer on an older JDK may not be able to resolve them. See
[Java Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Java-Versions#alpha-versions).

Sources and javadoc jars are published for every module, and the hosted javadoc is at
[docs.jake-moore.dev/KamiCommon](https://docs.jake-moore.dev/KamiCommon/).

## 4. Wire it up

If you are **shading**, you must start and stop the module yourself. Which class you call depends on
which module you shaded.

```java
public class YourPlugin extends KamiPlugin {
    @Override
    public void onEnableInner() {
        SpigotUtilsSource.onEnable(this);   // if you shaded spigot-utils
        // PluginSource.onEnable(this);     // if you shaded spigot-jar
    }

    @Override
    public void onDisableInner() {
        SpigotUtilsSource.onDisable();
        // PluginSource.onDisable();
    }
}
```

`KamiPlugin.onEnable()` and `onDisable()` are `final`, so you always override `onEnableInner()` and
`onDisableInner()`. Both are abstract, and your class will not compile without them.

If you are depending on the **KamiCommon plugin** being installed on the server, you call neither
source class; the plugin does it. Just implement the two inner methods.

## Where to go next

**Start here**
- [Modules and Shading](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Modules-and-Shading), covering which artifact to pick and what shading obliges you to do
- [Java Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Java-Versions), covering the Java 8 floor and its one exception

**Migrating**
- [v5 Migration Guide](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide), for upgrading from v4
