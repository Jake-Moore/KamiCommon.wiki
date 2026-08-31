# Welcome to KamiCommon v5 🚀

This guide will help you learn about the **new** features and APIs introduced in KamiCommon v5.

> **Note:** This is not a migration guide. If you are looking to migrate from v4 to v5, please refer to the [v5 Migration Guide](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide).
> **Note:** This is not a summary of v5 changes. If you are looking for a summary of changes, please refer to the [v5 Changes Summary](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Changes-Summary).

## KamiCommon Configuration Classes

In v5, certain hard coded KamiCommon properties were moved to configurable static sub-classes.  
Each configurable class is annotated with the new `com.kamikazejam.kamicommon.configuration.Configurable` annotation for easier identification and detection.

### The Current Configurable Classes

**`KamiCommand.Config`**
- Provides configurable options to previous hard-coded strings, color codes, and other properties used by the `KamiCommand` system.
- The `errorColorMini` and `errorParamColorMini` are also used internally to apply consistent color formatting to the error messages from the default Types (`com.kamikazejam.kamicommon.command.type.Type`)

**`KamiCommandHelp.Config`**
- Provides configurable options for the help command chat output: the title format, the title placeholder, and whether children are sorted. Colours come from `KamiCommand.Config`.

**`CommandPaging.Config`**
- Provides configurable options for pagination titles, formatting, and page navigation error messages.

**`TypeAbstractChoice.Config`**
- Provides configurable options for error messages used by the abstract choice logic.
- Configurable properties were directly converted from the previous v4 static variables on `TypeAbstractChoice`

**`MenuIcon.Config`**
- Provides configurable options for the default `ItemBuilder` used in the filler icon.

**`PaginatedMenuOptions.Config`**
- Provides configurable options for paginated menu title format, next/previous page icons, and next/previous inactive icons and corresponding messages.

**`OneClickMenuOptions.Config`**
- Provides configurable options for the default behavior (if filler icons should count as the one and only allowed click)

**`PaginatedMenuLoader.Config`**
- Provides configurable options for the default pagination layout used when none is specified.

**`Txt.Config`**
- Provides the global configuration options for the `Txt` utility class.
- Configuration options include the line length of titleized titles, the title padding character, title format, and title colors

**`MenuIconLoader.Config`**
- Provides configuration for the default hide-attributes behavior for all MenuIcons loaded via `MenuIconLoader`
    - Use `MenuIconLoader.Config#setHideIconAttributes(boolean)` to change the default behavior.
    - Use `MenuIconLoader.Config#isHideIconAttributes()` to check the current default behavior.

### Additional Changes

The v4 class: `com.kamikazejam.kamicommon.command.Lang` was removed, and replaced with `com.kamikazejam.kamicommon.command.KamiCommand.Config`
- The same messages are available, but under different static **getters and setters**

## New CommandPaging API Methods

Pagination Methods for Commands, located in `Txt` were reworked into a dedicated class:

> `com.kamikazejam.kamicommon.command.util.CommandPaging`

The New APIs are:

- **ADDED:** static access to `CommandPaging.PAGEHEIGHT_PLAYER`
- **ADDED:** static access to `CommandPaging.PAGEHEIGHT_CONSOLE`
- **ADDED:** `CommandPaging.titleizedPageTitle(KamiCommand command, String title, int pageNum, int pageCount)` (see javadoc)
- **ADDED:** `CommandPaging.getPage(KamiCommand command, List<VersionedComponent> lines, int pageNum, String title)` (see javadoc)
- **ADDED:** `CommandPaging.getPage(KamiCommand command, List<VersionedComponent> lines, int pageNum, String title, int pageheight)` (see javadoc)

## New API Methods

- **ADDED:** `Txt.getItemName(@Nullable ItemStack itemStack, VersionedComponent defaultName)`
    - Overload of `Txt.getItemName(@Nullable ItemStack itemStack)` allowing a custom default name to be supplied, which is used only if the item is null, empty or air. A valid item with no display name falls back to its material name.
- **ADDED:** `Txt.titleizedPageTitle(String title, int pageNum, int pageCount)`
- **ADDED:** `ObservableConfig.unregisterConfigObservers()` (see javadoc)
- **ADDED:** `ObservableConfig.reloadObservableConfig()` (see javadoc)
- **ADDED:** `PaginatedMenuLoader.loadMenu(ConfigurationSection, String key, @Nullable PaginationLayout)`
- **ADDED:** `PaginatedMenuLoader.loadMenu(ConfigurationSection, @Nullable PaginationLayout)`
- **ADDED:** `OneClickMenu.Builder.build(Player, MenuClick<OneClickMenu>)`
    - Provides an alternate way of building a `OneClickMenu`, using the `MenuClick` interface instead of a `MenuClickTransform`.

## KamiCommand System

### Command Permissions!

KamiCommon is a Paper Spigot API, but the commands system in KamiCommon never made good use of paper command APIs.  
v5 introduces a new permission system for commands, granting greater control over command tab completions and execution via Paper and its use of the Brigadier command system!

- **ADDED:** `KamiCommand.setBukkitCommandPermission(@Nullable String permission)` (see javadoc)
- **ADDED:** `KamiCommand.getBukkitCommandPermission()`

## CommandContext

v5 preserves the command label provided by the `CommandExecutor`, and stores it in the `CommandContext`.  
This is used internally for label passthrough on command suggestions, but it is accessible to all via:

- **ADDED:** `CommandContext.getLabel()`

### Misc

Added various utility methods to recreate the current command string (called the 'command line').  
Added various utility methods to create clickable components for suggesting completed commands.

- **ADDED:** `KamiCommand#getSuggestionClickable`
- **ADDED:** `KamiCommand#getSuggestionCommandLine`
- **ADDED:** `KamiCommand#getHelpClickable`
- **ADDED:** `KamiCommand#getHelpCommandLine`
- **ADDED:** `KamiCommand#getCurrentTemplateChainMini`
- **ADDED:** `KamiCommand#getCurrentTemplateUsageMini`
- **ADDED:** `KamiCommand#getCurrentCommandLine`
- **ADDED:** `KamiCommand#getFullTemplate` (replaces `#getTemplate`)

## Feature System

v5 introduces a new `Feature` system, which is an alternate to `Module`, for systems that need to be always-enabled.  
It is built on top of the new Subsystem abstraction, which centralizes the common functionality of `Module` and `Feature`.

While `Module` allows server admins to toggle them on/off, `Feature` is for systems that should always be active.  
`Feature` is an abstract class that extends `AbstractSubsystem`, and can be registered in similar ways to `Module`.

- **ADDED:** `com.kamikazejam.kamicommon.subsystem.feature.Feature`
- **ADDED:** `com.kamikazejam.kamicommon.subsystem.feature.FeatureConfig`
- **ADDED:** `com.kamikazejam.kamicommon.subsystem.feature.FeatureManager`

Create and register features like you would modules.  
Just swap the methods to the version with 'feature' instead of 'module' in the name.

### Subsystem Abstraction

The new `AbstractSubsystem` class is the base for both `Module` and `Feature`, it adds some new APIs:

- **ADDED:** `AbstractSubsystem#getConfigFileDestination()`
    - Fetch the file destination for the subsystem's config file.
    - Can be changed with an override in your own subsystem (module/feature) class.
- **ADDED:** `getConfigResourcePath()`
    - Fetch the resource path where the subsystem config is expected to be found in the jar.
    - Can be changed with an override in your own subsystem (module/feature) class.
- **ADDED:** `AbstractSubsystem#registerReloadHook(ObservableConfig)`
    - Register a reload hook so that when the subsystem config is reloaded, the provided `ObservableConfig` is also reloaded.
    - This is useful for automatically reloading the config when the subsystem is reloaded.

There are also some methods added to each specific subsystem class:

- **ADDED:** `Module#getModuleDataFolder()`
    - Fetch the dedicated data folder for this module.
- **ADDED:** `Feature#getFeatureDataFolder()`
    - Fetch the dedicated data folder for this feature.

## Supplemental KamiConfigs for Subsystems

Added the following Config Constructors that aim to automatically create a config with defaults supplied by a Subsystem resource file.  
These constructors **REQUIRE ADDITIONAL SET UP** to be fully functional (see below).

- **ADDED:** `KamiConfig(AbstractSubsystem<?,?>, File)`
- **ADDED:** `KamiConfig(AbstractSubsystem<?,?>, File, @Nullable Supplier<InputStream>)`
- **ADDED:** `KamiConfigExt(AbstractSubsystem<?,?>, File)`
- **ADDED:** `KamiConfigExt(AbstractSubsystem<?,?>, File, @Nullable Supplier<InputStream>)`

### Required Set Up for Supplemental Subsystem Configs

1. Each of your Subsystem implementations that uses these constructors **MUST** override `AbstractSubsystem#getSupplementalConfigResource` (see javadoc).

When overridden, that method tells the config constructor where to find a given resource file in the jar, which is required for the config to be created with defaults.  
If defaults are not required and you wish to skip this set up, you must supply `null` to the constructor's `Supplier<InputStream>` parameter.

## New Menu Options

### New PaginatedMenu Page Icon Options

New configurable options added to `PaginatedMenuOptions`:

- **ADDED:** `#getNextPageInactiveIcon()` and `#setNextPageInactiveIcon(MenuIcon<PaginatedMenu>)`
- **ADDED:** `#getPrevPageInactiveIcon()` and `#setPrevPageInactiveIcon(MenuIcon<PaginatedMenu>)`
- **ADDED:** `#getNoNextPageIconMessageMini()` and `#setNoNextPageIconMessageMini(@Nullable String)` (null = disabled, value is MiniMessage)
- **ADDED:** `#getNoPrevPageIconMessageMini()` and `#setNoPrevPageIconMessageMini(@Nullable String)` (null = disabled, value is MiniMessage)

The new 'inactive' icons can be set (defaults to null) to show a specific icon in place of the normal next/prev icon, when there is no next/previous page.  
This is useful if you'd like an icon to be present, instead of the current default behavior which is to hide the icon if there is no next/previous page.  
The configurable messages are only used if they are set to non-null values, and apply to the click action of the Inactive Icon.

### New SimpleMenuOptions

A class has been added for the `MenuOptions<M>` implementation for `SimpleMenu`:

> `com.kamikazejam.kamicommon.menu.api.struct.simple.SimpleMenuOptions`

This class was necessary in v5 due to the menu generic type changes, and to allow for future expansion of `SimpleMenu` options.

## Updated ItemBuilder APIs
The `ItemBuilder` class faced a rework in v5, and a few new classes and API methods were added for extendibility:
- **ADDED:** `com.kamikazejam.kamicommon.configuration.loader.ItemTypeLoader`
    - **ADDED:** `#loadType(ConfigurationSection section)`
        - Loads an `XMaterial` from the provided configuration section.
        - Supports both legacy Material-Data and modern Material names.
    - **ADDED:** `#loadTypeByString(String materialString, @Nullable Integer data)`
        - Loads an `XMaterial` from the provided material (in string form) and optional data value.
        - Supports both legacy Material-Data and modern Material names.
- **ADDED:** Method `ConfigurationSection#parseItemBuilder(String key)`
    - Parses an `ItemBuilder` from the provided configuration section key using the custom item format.
    - See the implementation in `ItemBuilderLoader` for details
- **ADDED:** Class `com.kamikazejam.kamicommon.item.ItemBuilderLoader`
    - **ADDED:** `#load(ConfigurationSection section)`
        - Loads an `ItemBuilder` from the provided configuration section key using the custom item format.
        - Supports all the same keys as before, except the nbt section (which is no longer supported).
        - See the javadoc and method implementation for details.
    - **ADDED:** `#loadPatches(ItemStack prototype, ConfigurationSection section)`
        - Loads only the patches (modifications) from the provided configuration section, applying them to a new `ItemBuilder` with the provided prototype `ItemStack`.
        - This is equivalent to the `#load` method except that the material/type keys are ignored (since the prototype is already provided).
        - See the javadoc and method implementation for details.


## New APIs after `5.0.0-alpha.20`

Everything above landed up to `5.0.0-alpha.20`. These arrived afterwards. For how to use them rather
than a list of what exists, follow the topic-page links.

### Text and components

The largest addition in v5. `VersionedComponent` works identically on every server from 1.8.8 to 26.2.

- **ADDED:** `NmsAPI.getVersionedComponentSerializer()`, the entry point
- **ADDED:** `VersionedComponentSerializer` with `fromMiniMessage(String)`,
  `fromMiniMessage(String, TextPlaceholder...)`, `fromPlainText`, `fromLegacyAmpersand`,
  `fromLegacySection`, `fromJson`
- **ADDED:** `VersionedComponent` with `sendTo(...)`, `append`, `click`, `hover`, `hoverItem`,
  `decorate`, `createInventory`, and five `serialize*` methods
    - `hoverItem(ItemStack)` shows an item on hover, with its name, lore and enchantments. It requires
      1.16.5 or older, or 1.18.2 or newer, and throws `UnsupportedOperationException` on 1.17 through
      1.18.1. On 1.8 through 1.12 the item's `Damage` value is not carried, so a variant or a damaged
      item hovers as its base form
- **ADDED:** `TextPlaceholder.literal / miniMessage / component`. `literal` is the escape-safe form for
  user input
- **ADDED:** `ClickAction`, `TextDecoration`
- **ADDED:** `VersionedComponentUtil`, for display name and lore on `ItemMeta`, on any version
- **ADDED:** `ComponentLogger`, and `KamiPlugin#getColorComponentLogger()`
- **ADDED:** `MiniMessageBuilder` in `com.kamikazejam.kamicommon.text`, for multi-line messages from config
  with replacements and PlaceholderAPI
- **ADDED:** `ColoredStringParser.parse(String)`, which detects whether a config string is legacy or
  MiniMessage
- **ADDED:** `ModernVersionedComponent#asNativeComponent()`, returning the server's own Adventure component, on
  1.18.2 and above, behind an `instanceof` check

→ [Text and Components](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Text-and-Components) ·
[Adventure and Server Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Adventure-and-Server-Versions)

### Configuration

- **ADDED:** `ConfigSource`, `FileConfigSource`, `StringConfigSource` in
  `com.kamikazejam.kamicommon.yaml.source`. A config can now be backed by an in-memory YAML string
- **ADDED:** `StandaloneConfig(LoggerService, ConfigSource, @Nullable Supplier<InputStream>)`, and the
  matching `KamiConfig` and `KamiConfigExt` constructors. `StandaloneConfigExt` keeps only its two
  `File`-based constructors
- **ADDED:** `YamlDefaultsUtil`, `NodePair` and `YAMLParser`, promoted to public in
  `com.kamikazejam.kamicommon.yaml.util`

→ [Configuration System](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Config-System)

### Redis

- **ADDED:** `RedisConf.fromUrl(String)`, which parses `redis://` and `rediss://`, with optional
  `user:pass@`, port and `/database`
- **ADDED:** `RedisConf` fields `username` (ACL user), `database` and `ssl`, with matching constructors
  and `RedisConf.of(address, port, username, password)`
- **ADDED:** `RedisConf.DEFAULT_PORT`, and `equals` / `hashCode` / `toString`, which the connection
  cache relies on

→ [Redis](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Redis)

### Database

- **ADDED:** `Database#shutdown()`, which closes the connection pool. There was previously no way to close it

→ [Database](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Database)

### Utilities

- **ADDED:** `LegacyColors#strip(String)` and `LegacyColors.STRIP_COLOR_PATTERN`
- **ADDED:** `TextUtil` in `shared-utils`, carrying `capitalize(String)` and `IntegerToRomanNumeral(int)`
- **ADDED:** `ItemBuilder(Material)` constructor, alongside the `ItemStack` and `XMaterial` forms

### Tooling

- **ADDED:** `/kc nmsproviders`, which shows the NMS implementation resolved for each capability on this
  server
- **ADDED:** `/kc texttest`, which asserts on what `VersionedComponent` emits on this server, one
  greppable pass or fail line per case
- **ADDED:** `-sources` and `-javadoc` jars on all six published coordinates, and hosted javadoc at
  [docs.jake-moore.dev/KamiCommon](https://docs.jake-moore.dev/KamiCommon/)

---

> **Scope:** every API added in `5.0.0`, in the order it arrived. For how to use these rather than a list of what exists, follow the topic-page links in each section.
