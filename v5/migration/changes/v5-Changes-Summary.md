# Welcome to KamiCommon v5 🚀

This guide will help you learn more about the changes in KamiCommon v5, and how to make use of them.

> **Note:** This is not a migration guide. If you are looking to migrate from v4 to v5, please refer to the [v5 Migration Guide](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide).
> **Note:** This is not a new API guide. If you are looking for New APIs, please refer to the [v5 New APIs](https://github.com/Jake-Moore/KamiCommon/wiki/v5-New-APIs).

## Overview

KamiCommon v5 represents a significant evolution of the framework, introducing new architectural patterns, improved type safety, and enhanced configuration systems. This version focuses on better separation of concerns, more flexible subsystem management, and improved developer experience.

## Package Restructuring

### Module System Reorganization

The entire module system has been reorganized under a new `subsystem` package structure:

- **MOVED:** `com.kamikazejam.kamicommon.modules` → `com.kamikazejam.kamicommon.subsystem.module`
- **MOVED:** `com.kamikazejam.kamicommon.modules.integration` → `com.kamikazejam.kamicommon.subsystem.integration`

This change introduces a new abstraction layer that allows for different types of subsystems beyond just modules.

### Configuration System Updates

The configuration observer system has been relocated and enhanced:

- **MOVED:** `com.kamikazejam.kamicommon.configuration.spigot.ConfigObserver` → `com.kamikazejam.kamicommon.configuration.spigot.observe.ConfigObserver`
- **ADDED:** New `ObservableConfig` interface for standardized config observation

## New Subsystem Architecture

### Feature System

v5 introduces a new `Feature` system as an alternative to `Module`:

- **ADDED:** `Feature` class for **always-enabled** systems
- **ADDED:** `FeatureConfig` for feature-specific configuration
- **ADDED:** `FeatureManager` for feature lifecycle management

Features are built on the same `AbstractSubsystem` foundation as modules, providing a unified approach to system management.

### AbstractSubsystem Foundation

The new `AbstractSubsystem` class provides common functionality for both modules and features:

- **ADDED:** `getConfigFileDestination()` for config file management
- **ADDED:** `getConfigResourcePath()` for resource path configuration
- **ADDED:** Enhanced logging capabilities through `LoggerService` integration

## Enhanced Configuration System

### Configurable Classes

v5 introduces a new annotation-based configuration system:

- **ADDED:** `@Configurable` annotation for easy identification
- **ADDED:** Static configuration classes for various systems:
  - `KamiCommand.Config`
  - `KamiCommandHelp.Config`
  - `CommandPaging.Config`
  - `TypeAbstractChoice.Config`
  - `MenuIcon.Config`
  - `PaginatedMenuOptions.Config`
  - `OneClickMenuOptions.Config`
  - `PaginatedMenuLoader.Config`
  - `Txt.Config`

### Constructor Improvements

The configuration system has been modernized with better dependency injection:

- **REFACTORED:** All config constructors now use `Supplier<InputStream>` instead of boolean flags
- **REMOVED:** Dependencies on `JavaPlugin` in favor of `LoggerService`
- **IMPROVED:** Better control over when and how defaults are applied

## Command System Enhancements

### Label Passthrough

v5 preserves command labels for better integration with Paper's Brigadier system:

- **ADDED:** `CommandContext.getLabel()` for accessing the original command label
- **REFACTORED:** `execute()` method signature updated to include label parameter
- **IMPROVED:** Better support for command suggestions and tab completion

### Permission System

v5 introduces proper permission support for commands:

- **ADDED:** `KamiCommand.setBukkitCommandPermission(String permission)`
- **ADDED:** `KamiCommand.getBukkitCommandPermission()`
- **IMPROVED:** Integration with Paper's Brigadier command system
- **NOTE:** If `setBukkitCommandPermission` is not called, the system will automatically fall back to using any `RequirementHasPerm` requirements added to the command as the permission source

### Command Paging

Pagination functionality has been extracted into a dedicated class:

- **MOVED:** All command-related pagination methods from `Txt` to `CommandPaging`
- **ADDED:** New pagination APIs with better organization
- **IMPROVED:** Configurable pagination messages and formatting

## Menu Framework Improvements

### Type Safety Enhancements

The menu system now provides better generic type safety:

- **REFACTORED:** All menu classes now use generic type parameters (`Menu<M extends Menu<M>>`)
- **IMPROVED:** Better compile-time type checking for menu operations
- **ENHANCED:** Type-safe access to menu-specific functionality

### Click System Consolidation

Menu click handling has been simplified and consolidated:

- **ADDED:** `MenuClickData<M>` wrapper for comprehensive click information
- **ADDED:** `PlayerClickData<M>` wrapper for player-inventory specific click data
- **REFACTORED:** All click interfaces now use the new wrapper system
- **REMOVED:** Redundant click transform classes in favor of unified approach

### Menu Options and Events

The modification interface system has been simplified:

- **REFACTORED:** Complex modification interfaces replaced with Java `Consumer` functional interfaces
- **IMPROVED:** More intuitive API for customizing menu behavior
- **ENHANCED:** Better separation of concerns between options and events

## Redis System Simplification

### Generic Type Removal

The Redis system has been simplified by removing generic type parameters:

- **REFACTORED:** `RedisChannel<T>` → `RedisChannel`
- **REFACTORED:** `RedisMultiChannel<T>` → `RedisMultiChannel`
- **REFACTORED:** `RedisChannelCallback<T>` → `RedisChannelCallback`
- **IMPROVED:** All Redis operations now work with raw strings for simplicity
- **REASON:** This change was necessary due to the removal of the Jackson library, which previously provided automatic JSON serialization/deserialization. Without Jackson, all Redis channels now use plain String data for publishing and subscribing

### API Consolidation

Redundant Redis APIs have been consolidated:

- **REMOVED:** `RedisChannelRaw` class (functionality merged into `RedisChannel`)
- **REMOVED:** All `*Raw` methods (replaced with standard methods)
- **IMPROVED:** Cleaner, more consistent API surface

## Dependency Management

### Jackson Removal

Jackson has been completely removed from KamiCommon:

- **REMOVED:** `jackson-databind` and `jackson-annotations` dependencies
- **REMOVED:** `JacksonUtil` utility class
- **NOTE:** If you were using Jackson directly, you'll need to add your own dependency

### Internal Improvements

Various internal improvements have been made:

- **REMOVED:** Unused static constants from type system classes
- **REFACTORED:** Better organization of utility methods
- **IMPROVED:** Cleaner separation between public and internal APIs

## Migration Support

### Deprecated API Cleanup

Previously deprecated APIs have been removed:

- **REMOVED:** `ModuleManager.get(Class<T> moduleClass)`
- **REMOVED:** `KamiPlugin.getModule(Class<M> moduleClass)`
- **NOTE:** Use your own singleton management for modules instead

### Configuration Migration

The new configuration system provides migration paths:

- **REPLACED:** `Lang` class functionality moved to `KamiCommand.Config`
- **IMPROVED:** Better organization of configurable options
- **ENHANCED:** More flexible configuration management


## ItemBuilder System Overhaul (alpha.17)

### Prototype/Patch Architecture

The `ItemBuilder` system has undergone a major architectural redesign inspired by Paper's Data Component API:

- **REFACTORED:** `IBuilder` from abstract class to sealed interface `IBuilder<T extends IBuilder<T>>`
- **ADDED:** Prototype/patch model with immutable prototype `ItemStack`
- **REFACTORED:** `#getBase()` → `#getPrototype()` for clarity and immutability
- **ADDED:** `#cloneWithNewPrototype(...)` methods for creating new instances with different prototypes
- **REASON:** This change enables better type safety and follows modern API design patterns

### Constructor Simplification

The `ItemBuilder` constructors have been streamlined and rationalized:

- **REMOVED:** `ItemBuilder()` parameterless constructor
- **RELOCATED:** `ItemBuilder(ConfigurationSection)` → `ItemBuilder.load(ConfigurationSection)`
- **REMOVED:** All constructors with `@Nullable OfflinePlayer` parameters
- **REMOVED:** Legacy constructors for pre-1.13 data values
- **REMOVED:** Convenience constructors (`ItemBuilder(XMaterial, int amount)`, etc.)
- **NOTE:** All constructors now require a prototype `ItemStack` to establish the base item

### Type Immutability

Material and type changes are no longer supported after creation:

- **REMOVED:** `#setMaterial(Material)`, `#setMaterial(XMaterial)`, `#setType(XMaterial)`, and `#setBase(ItemStack)`
- **ADDED:** `#cloneWithNewPrototype(...)` methods as replacement for material changes
- **REASON:** The prototype/patch model requires an immutable base to ensure consistency

### API Modernization

Various methods have been updated for consistency and modern Java conventions:

- **REFACTORED:** `#getUnbreakable()` → `#isUnbreakable()` for boolean naming conventions
- **REFACTORED:** `#addGlow(boolean glow)` → `#setGlow(boolean glow)` for clarity
- **REFACTORED:** `short getDamage()` → `int getDamage()` and updated to refer to actual durability
- **REFACTORED:** `List<ItemFlag> getItemFlags()` → `Set<XItemFlag> getItemFlags()`
- **REFACTORED:** `#addEnchantment(XEnchantment, Integer)` → `#setEnchantment(XEnchantment, Integer)`
- **REFACTORED:** `#addFlag(ItemFlag)` → `#addItemFlag(XItemFlag)`

### NBT Integration Removal

NBT handling has been removed from `ItemBuilder`:

- **REMOVED:** `#getNbtData()` and `#loadNBT(ConfigurationSection)` methods
- **NOTE:** NBT operations should now be performed after building the `ItemStack` using the transitive `NBT-API` dependency
- **REASON:** Removed due to poor type safety and minimal user adoption

### Configuration Integration Updates

Configuration-related functionality has been reorganized:

- **REMOVED:** `ConfigurationSection#setItemBuilder(String, IBuilder)` and `#getItemBuilder(String, IBuilder)`
- **ADDED:** `ConfigurationSection#parseItemBuilder(String key)` for loading from config
- **ADDED:** `ItemTypeLoader` class for handling item type loading from configuration
- **IMPROVED:** Better separation between item building and configuration parsing

### Menu System Integration

Menu-related APIs have been updated to use the new `ItemBuilder` system:

- **REFACTORED:** All `IPageIconsAccess` and `IMenuIconsAccess` methods now accept `ItemBuilder` instead of `IBuilder`
- **REFACTORED:** `MenuIcon` class updated to use `ItemBuilder` throughout
- **REFACTORED:** `MenuIconModifier` interfaces now **return** `ItemBuilder` objects instead of void modification
- **NOTE:** The modifier interface change enables prototype switching when needed

## Plugin Integration Removal

### Dependency Cleanup

Three major plugin integrations have been removed to reduce complexity:

- **REMOVED:** Citizens Plugin API and soft dependency
- **REMOVED:** ItemsAdder Plugin API and soft dependency
- **REMOVED:** MythicMobs Plugin API and soft dependency
- **REASON:** These integrations added maintenance overhead and were not widely used

### API Removals

The following integration-related APIs have been removed:

- **REMOVED:** `IAItemBuilder` class for ItemsAdder integration
- **REMOVED:** `AbstractSubsystem` integration callback methods (`#onItemsAdderLoaded()`, etc.)
- **REMOVED:** `KamiPlugin` integration detection methods (`#hasItemsAdder()`, etc.)
- **REMOVED:** All internal integration classes and managers

### Migration Path

For users who relied on these integrations:

- **REPLACE:** Integration callbacks with direct Bukkit event listening
- **REPLACE:** Plugin detection methods with direct plugin manager checks
- **NOTE:** See `ItemBuilder` Javadoc for ItemsAdder integration recommendations


---

> Last Updated: September 1, 2025, for commit a23c4493335e7e918479c3292e9a15afd1d80e4a