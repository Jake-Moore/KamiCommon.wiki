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
- The `errorColor` and `errorParamColor` are also used internally to apply consistent color formatting to the error messages from the default Types (`com.kamikazejam.kamicommon.command.type.Type`)

**`KamiCommandHelp.Config`**
- Provides configurable options for the help command chat output, including title format and colors.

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

- **ADDED:** static access to `CommandPage.PAGEHEIGHT_PLAYER`
- **ADDED:** static access to `CommandPage.PAGEHEIGHT_CONSOLE`
- **ADDED:** `CommandPaging.titleizedPageTitle(KamiCommand command, String title, int pageNum, int pageCount)` (see javadoc)
- **ADDED:** `CommandPaging.getPage(KamiCommand command, List<KMessageSingle> lines, int pageNum, String title)` (see javadoc)
- **ADDED:** `CommandPaging.getPage(KamiCommand command, List<KMessageSingle> lines, int pageNum, String title, int pageheight)` (see javadoc)

## New API Methods

- **ADDED:** `Txt.getItemName(@Nullable ItemStack itemStack, String defaultName)`
    - Overload of `Txt.getItemName(@Nullable ItemStack itemStack)` allowing a custom default name to be supplied, which is used if the item is invalid or does not have a custom display name.
- **ADDED:** `Txt.titleizedPageTitle(String title, int pageNum, int pageCount, List<String> args)`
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
- **ADDED:** `KamiCommand#getCurrentTemplateChain`
- **ADDED:** `KamiCommand#getCurrentTemplateUsage`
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
- **ADDED:** `#getNoNextPageIconMessage()` and `#setNoNextPageIconMessage(@Nullable String)` (null = disabled)
- **ADDED:** `#getNoPrevPageIconMessage()` and `#setNoPrevPageIconMessage(@Nullable String)` (null = disabled)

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


---

> Last Updated: September 1, 2025, for commit a23c4493335e7e918479c3292e9a15afd1d80e4a
