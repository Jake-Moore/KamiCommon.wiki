# Migrating from `5.0.0-alpha.20` to `5.0.0` 🚀

This guide covers the changes made **after** `5.0.0-alpha.20`, which is where the v5 documentation
previously stopped. If you have been tracking the v5 pre-releases, this is the page that gets you to the
stable release.

> **Note:** If you are coming from **v4**, start with the [v5 Migration Guide](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide) instead. Several items below refer to APIs that only ever existed inside v5, and you will never have used them.
> **Note:** For how a system works rather than what changed, the topic pages are linked throughout.

## ⚠️ BREAKING Text and Component Changes

This is the largest change in the window. Coloured `String`s were replaced by `VersionedComponent`
across the item, menu, command and logging APIs.

- **DEPRECATED:** every `String` overload on `IBuilder` / `ItemBuilder` for names and lore, as of
  `5.0.0-alpha.26`
    - **USE:** `displayName(VersionedComponent)`, `lore(VersionedComponent...)`,
      `lore(List<VersionedComponent>)`, `addLoreComponents(...)`
- **REMOVED:** `VersionedComponent#asInternalComponent()`
    - **USE:** `#serializeJson()`
- **REMOVED:** `VersionedComponentSerializer#fromInternalComponent(Component)`
    - **USE:** `#fromJson(String)`
- **REMOVED:** the entire `ShadedComponentBridge` apparatus, which existed only to serve those two

Both removed methods handed back the shaded Adventure component. Once that package was hidden from
consumers they became unusable by construction: you cannot name the type, declare a variable for it, or
cast it. Migration by what you were doing with it:

| you called it to… | use instead |
|---|---|
| serialize or store a component | `serializeJson()` and `fromJson(String)` |
| attach a click or hover | `VersionedComponent#click(ClickAction, String)`, `#hover(VersionedComponent)` |
| turn italics off before `ItemMeta` | nothing, item text is written upright for you |
| build a `TagResolver` at the call site | `fromMiniMessage(String, TextPlaceholder...)` |
| get the server's real Adventure component | `instanceof ModernVersionedComponent` then `asNativeComponent()` |

See [Text and Components](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Text-and-Components).

### The shaded Adventure is no longer importable

- **BREAKING:** `import com.kamikazejam.kamicommon.nms.text.kyori.*` **no longer compiles**

The relocated Adventure moved into a nested jar at `internal-libs/adventure.jar`, loaded through a child
classloader. Java's classpath has no nested-jar support, so `javac` cannot reach it. Declaring the
dependency runtime-only would not have the same effect, because scope metadata cannot conceal bytes that
are physically present in a jar, and nesting additionally survives a consumer shading KamiCommon into
their own jar.

If you were importing it, you now either use `VersionedComponent` (which covers building, styling,
clicking, hovering and sending on every version) or shade your own Adventure. See
[Adventure and Server Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Adventure-and-Server-Versions).

- **CHANGED:** servers on **1.18.2 and above** now use the server's own Adventure rather than the bundled
  copy. The boundary was previously 1.21.4. `instanceof ModernVersionedComponent` now succeeds from
  1.18.2 up.

### New text APIs in this window

- **ADDED:** `MiniMessageBuilder` in `com.kamikazejam.kamicommon.text`, for multi-line messages, config
  loading, replacements and PlaceholderAPI in one object
- **ADDED:** `ComponentLogger`, and `KamiPlugin#getColorComponentLogger()`. The old string logger getter
  is deprecated
- **ADDED:** `TextPlaceholder`, `ClickAction`, `TextDecoration`, `VersionedComponentUtil`
- **ADDED:** `ColoredStringParser`, which detects whether a config string is legacy or MiniMessage

## ⚠️ BREAKING Legacy Colour Utility Changes

- **REMOVED Class:** `com.kamikazejam.kamicommon.util.StringUtil`
    - **USE:** `com.kamikazejam.kamicommon.util.LegacyColors`, same package, marked `@Obsolete`

Carried across unchanged: `COLOR_CHAR`, `t(String)`, `t(String, boolean)`, `t(List<String>)`,
`t(String...)`, `reverseT(String)`, `reverseT(List<String>)`, `reverseT(String[])`. `LegacyColors` also
adds `strip(String)` and `STRIP_COLOR_PATTERN`.

Moved to `TextUtil` in `shared-utils`: `capitalize(String)` and `IntegerToRomanNumeral(int)`.

**Removed with no replacement anywhere in v5:** `r(String, String, String)`, `r(List, String, String)`,
`r(String[], String, String)`, all three `rt(...)` overloads, `listToString(List<String>)`, both
`combine(...)` overloads, and `subList(String[], int, int)`.

- **REMOVED:** `StringUtilP.p(player, s)`
    - **USE:** `SoftPlaceholderAPI.setPlaceholders(player, s)`,
  plus `LegacyColors.t(s)` if you also wanted colours

## ⚠️ BREAKING Configuration Changes

`File` became `ConfigSource` throughout, so a config can now be backed by an in-memory string rather than
a file.

- **REFACTORED:** `AbstractConfig#getFile()` → `#getSource()`, returning `ConfigSource`
- **REFACTORED:** `MemorySectionMethods#save(File)` → `#save(ConfigSource)`
- **REFACTORED:** `AbstractYamlHandler(AbstractConfig, File, Supplier)` → `(AbstractConfig, ConfigSource, Supplier)`
- **REFACTORED:** `abstract T newConfig(MappingNode, File)` → `(MappingNode, ConfigSource)`
- **REFACTORED:** `YamlHandlerStandalone(..., File, ...)` → `(..., ConfigSource, ...)`
- **ADDED:** `StandaloneConfig(LoggerService, ConfigSource, @Nullable Supplier<InputStream>)`.
  `StandaloneConfigExt` keeps only its two `File`-based constructors
- **ADDED:** `ConfigSource`, `FileConfigSource`, `StringConfigSource` in
  `com.kamikazejam.kamicommon.yaml.source`
- **ADDED:** `YamlDefaultsUtil`, `NodePair` and `YAMLParser`, promoted from private/nested to public in
  `com.kamikazejam.kamicommon.yaml.util`
- **MOVED:** `ConfigObserver` and `ObservableConfig` from
  `com.kamikazejam.kamicommon.configuration.spigot.observe` in `spigot-utils` to
  `com.kamikazejam.kamicommon.configuration.observe` in `standalone-utils`. Update your imports; the
  move also makes them available to standalone consumers

**Behaviour changes with no signature change:**

- `loadConfig` **no longer calls `System.exit(0)`** when it cannot create the config file
- `save()` clears the changed flag **only if the write succeeded**. A failed write no longer leaves a
  dirty config looking clean
- `save()` on a read-only source is a no-op returning `false`, not an exception
- a source with no content starts from an empty document instead of erroring

See [Configuration System](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Config-System).

## ⚠️ BREAKING Redis Changes

- **ADDED:** `RedisConf` fields `username` (ACL user), `database` and `ssl`, with matching constructors
- **ADDED:** `RedisConf.fromUrl(String)`, accepting `redis://` and `rediss://`
- **ADDED:** `RedisConf.equals` / `hashCode` / `toString`
- **CHANGED:** `RedisAPI#shutdown()` is now a **release, not a close**

The connection cache never worked before: `RedisConnector` keyed its maps on `RedisConf`, which had only
identity equality, so every `getAPI(...)` built another client with its own connections and threads.
Adding value semantics makes the documented reuse real, and that meant `shutdown()` had to change. One
caller closing the connection would otherwise take it away from every other caller in the same JVM. The
client now closes only when its last holder releases it, and a spent instance must be re-fetched with
`RedisConnector.getAPI(...)`.

- **CHANGED:** empty strings passed to `RedisConf` are normalised to `null`, so
  `new RedisConf("h", 6379, "")` no longer sends an empty password
- **CHANGED:** `RedisConf#getURI()` now carries the database index and TLS flag, where it previously
  hardcoded `withSsl(false)` and never set a database

See [Redis](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Redis).

## ⚠️ BREAKING Database Changes

- **CHANGED:** `Database#getConnection()` is now `@NotNull` and **throws** instead of returning `null`
    - `RuntimeException` when the pool cannot hand out a connection
    - `IllegalStateException` when called after `shutdown()`
    - Every `if (conn == null)` branch in your code is now dead
- **ADDED:** `Database#shutdown()`, which closes the pool. There was previously no way to close it
- **ADDED:** an explicit Java 11 guard, throwing `IllegalStateException` naming your Java version rather
  than an `UnsupportedClassVersionError` naming a relocated class
- **CHANGED:** the MySQL driver class is now detected rather than hardcoded, so non-shaded consumers work
- **REMOVED:** the `useSSL=false` property map. It was applied after the datasource was constructed and
  never took effect, so runtime behaviour is unchanged

See [Database](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Database).

## ⚠️ BREAKING Command Configuration Changes

- **CHANGED:** every `KamiCommand.Config`, `CommandPaging.Config` and `TypeAbstractChoice.Config` value
  is now **MiniMessage**, and the accessors carry a `Mini` suffix
- **CHANGED:** placeholders that were literal substrings are now MiniMessage tags:
    - `{REPLACEMENT}` → `<replacement>`
    - `{prevPage}` → `<prev_page>`, `{nextPage}` → `<next_page>`
    - A custom format still using the old literals renders them as visible text and loses the click
      actions
- **REFACTORED:** `TypeAbstractException#extractErrorMessage` → `#extractErrorMessageMini`
    - The old name still compiles as a new method and is **never called**
- **DEPRECATED:** `KamiCommonException#addMsg(String)`
    - **USE:** `addMsgFromMiniMessage(String)`, `addMsgFromLegacyColors(String)`, or
      `addMsg(VersionedComponent)`
- **REFACTORED:** `KamiCommonException#getKMessage()` → `#getComponent()`

See [KamiCommand](https://github.com/Jake-Moore/KamiCommon/wiki/v5-KamiCommand).

## ⚠️ BREAKING NmsVersionParser Changes

`NmsVersion.getFormattedNmsInteger()` keeps its signature and changes its output for calendar versions.

- **Legacy `1.x` values are unchanged**, digit for digit: `1.8` → 1080, `1.8.8` → 1088, `1.20.4` → 1204,
  `1.21.10` → 12110. Every threshold you already wrote still works
- **Major 2 and above** now use `major*10000 + minor*100 + patch`: `26.2` → 260200. The old formula gave
  2620, which sorted *below* `1.21.11` → 12111
- Trailing non-numeric components are now tolerated, because Paper 26.x reports `26.2.build.115-stable`.
  The old parser threw on every 26.x server

**If you stored a v4- or early-v5-computed number for a calendar version, recompute it.**

## Config keys that now work, and one that moved

- **FIXED:** `unbreakable:` and `hide-attributes:` in an item or icon section were read through a check
  that could never return true, so both were silently ignored. They now apply. If you set either in a
  config and wondered why nothing happened, it will start working
    - On a menu icon, `hide-attributes: false` can now suppress the global default. Previously the
      default applied whatever you wrote
- **CHANGED:** a subsystem's config key now normalises spaces to underscores for **features** as well as
  modules, from one shared derivation on `AbstractSubsystem`
    - Only affects a `Module` or `Feature` whose `getName()` contains a space. `MyFeature` is unchanged;
      `My Feature` moves from `features.My Feature.featurePrefix` to
      `features.My_Feature.featurePrefix`
    - Modules already normalised, so this only closes the gap on the feature side. Rename the key in
      `features.yml` if you have one; the existing "missing string key, using default" warning names
      exactly what it looked for

## Java 8 floor

- **CHANGED:** every module now compiles to Java 8 and publishes `org.gradle.jvm.version = 8`, from
  `alpha.40` onward. What each declared before that differs by module:

  | module | up to `alpha.36` | `alpha.37` to `alpha.39` |
  |---|---|---|
  | `spigot-jar` | 21 | 25 |
  | `spigot-utils` | 21 | 21 |
  | `shared-utils`, `shared-jar`, `standalone-utils`, `standalone-jar` | 17 | 17 |

  So a consumer of `spigot-utils` or `spigot-jar`, which is what a Spigot plugin declares, needed a JDK
  21 to resolve any alpha before `alpha.40`. `com.kamikazejam.kamicommon.database` is the single
  exception in the current release, at Java 11. See
  [Java Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Java-Versions) for more

> ⚠️ **Do not use `spigot-jar` `5.0.0-alpha.37` through `alpha.39`.** They publish
> `org.gradle.jvm.version = 25`, so no Gradle consumer running a JDK below 25 can resolve them. Use
> `alpha.40` or later.

- **CHANGED:** six hierarchies lost the `sealed` keyword, because sealed types are Java 17 and have no
  Java 8 spelling: `Patch`, `IBuilder`, `AbstractMenu`, `AbstractMenuBuilder`, `MenuIconModifier`,
  `MenuSize`. They are now marked `@ApiStatus.NonExtendable` and closed by a build check instead. The
  compiler will no longer stop you extending them; please still do not

See [Java Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Java-Versions).

## Module relocations

Moved from `standalone-utils` to `shared-utils`, in the **same packages**, so no import changes are
needed. The point is that `shared-jar`-only consumers now get them too:

`util/DiskUtil`, `util/Preconditions`, `util/TimeUtil`, `util/collections/{ContainerUtil, KamiList,
KamiMap, KamiSet, KamiTreeSet}`, `util/data/{ANSI, Pair, SimpleStringCoder, TriState, Tuple}`.

## Other removals

- **MOVED:** `nms.abstraction.entity.EntityMethodsPre_1_13` left the documented `api` surface and is no
  longer in the aggregated javadoc. It still ships and is still on your compile classpath, so nothing
  breaks. Prefer `AbstractEntityMethods`, which declares `getSpawnerType` and `setSpawnerType`
- **REMOVED:** NBT support on `ItemBuilder`: `getNbtData()`, `loadNBT(ConfigurationSection)` and the
  `nbt:` config section
    - Apply NBT after `build()` using the bundled NBT-API. An `nbt:` block in an existing config is
      ignored, and now logs a warning naming the config path

## New APIs added in this window

Beyond the text APIs listed above:

- `RedisConf.fromUrl(String)`, ACL usernames, database index and TLS
- `Database#shutdown()`
- `ConfigSource`, `FileConfigSource`, `StringConfigSource`
- `LegacyColors#strip(String)` and `STRIP_COLOR_PATTERN`
- `TextUtil` in `shared-utils`
- `ItemBuilder(Material)` constructor
- `KamiCommand#setBukkitCommandPermission(String)` and `#getBukkitCommandPermission()`
- `/kc nmsproviders`, a diagnostic showing which NMS implementation resolved for each capability
- sources and javadoc jars on all six published coordinates, and hosted javadoc at
  [docs.jake-moore.dev/KamiCommon](https://docs.jake-moore.dev/KamiCommon/)
