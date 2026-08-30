# Welcome to KamiCommon v5 🚀

An overview of what changed in v5 and where the detail lives. Each item links to the page that documents
it properly.

> **Note:** This is not a migration guide. To upgrade from v4, use the [v5 Migration Guide](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide). If you tracked the pre-releases, use [alpha.20 → 5.0.0](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide-alpha.20-to-5.0.0).
> **Note:** This is not a new API guide. For those, see [v5 New APIs](https://github.com/Jake-Moore/KamiCommon/wiki/v5-New-APIs).

## Overview

v5 is a large evolution of the framework: a new subsystem architecture, a configuration system built on
dependency injection, a cross-version component API replacing coloured strings, and a Java 8 floor that
makes every module loadable on servers from 1.8.8 upward.

## Text replaced strings

`VersionedComponent` is now the currency for all user-facing text, on every server from 1.8.8 to 26.2.
`ItemBuilder`, menus, commands and logging all take it, and the `String` overloads are deprecated.
Servers from 1.18.2 use their own Adventure; older ones use a bundled copy sealed inside a nested jar
that consumers cannot import.

→ [Text and Components](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Text-and-Components) ·
[Adventure and Server Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Adventure-and-Server-Versions)

## Package Restructuring

### Module System Reorganization

- **MOVED:** `com.kamikazejam.kamicommon.modules` → `com.kamikazejam.kamicommon.subsystem.module`
- **MOVED:** `...modules.integration` → `...subsystem.integration`

### Configuration System Updates

- **MOVED:** `...configuration.spigot.ConfigObserver` → `...configuration.observe.ConfigObserver`, and from
  `spigot-utils` to `standalone-utils`
- **ADDED:** `ObservableConfig`, implemented by `KamiConfig`, `KamiPlugin`, `AbstractSubsystem` and
  `StandaloneConfig`

## New Subsystem Architecture

### Feature System

`Feature` joins `Module` on a shared `AbstractSubsystem` base. A `Module` can be toggled off by an admin;
a `Feature` is always enabled. Both get their own config, commands and lifecycle.

→ [Subsystems](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Subsystems)

## Enhanced Configuration System

### Configurable Classes

Hard-coded strings moved into static `Config` classes marked `@Configurable`: `KamiCommand.Config`,
`KamiCommandHelp.Config`, `CommandPaging.Config`, `TypeAbstractChoice.Config`, `MenuIcon.Config`,
`MenuIconLoader.Config`, `PaginatedMenuOptions.Config`, `OneClickMenuOptions.Config`,
`PaginatedMenuLoader.Config`, `Txt.Config`. Values that hold formatted text are MiniMessage, and those
accessors carry a `Mini` suffix.

### Constructor Improvements

Config constructors take a `@Nullable Supplier<InputStream>` instead of a boolean flag. `KamiConfig`
still takes a plugin or a subsystem; the class that swapped `JavaPlugin` for `LoggerService` is
`YamlHandler`, the handler beneath it. `File` later became `ConfigSource`, so a config can be backed
by an in-memory string.

→ [Configuration System](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Config-System)

## Command System Enhancements

Commands preserve the label that was typed, gained real Bukkit permissions for Brigadier tab completion,
and pagination moved from `Txt` into a dedicated `CommandPaging`.

→ [KamiCommand](https://github.com/Jake-Moore/KamiCommon/wiki/v5-KamiCommand)

## Menu Framework Improvements

Menus are generic on their own type (`Menu<M extends Menu<M>>`), clicks were consolidated into one
`MenuClick<M>` interface receiving a `MenuClickData<M>` wrapper, and the modification interfaces were
replaced by plain `Consumer`s.

→ [Menus](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Menus) ·
[Menu Configuration](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Menu-Config)

## ItemBuilder Overhaul

`IBuilder` became an interface, marked `@ApiStatus.NonExtendable`, and `ItemBuilder` moved to a
prototype/patch model inspired by
Paper's Data Component API. Twelve constructors became three, the material is immutable after
construction, and NBT config support was removed.

→ [ItemBuilder](https://github.com/Jake-Moore/KamiCommon/wiki/v5-ItemBuilder)

## Redis and Database

Redis channels lost their generics and work in plain strings, then gained ACL usernames, connection URL
parsing, and connection reuse that actually works. `Database` now throws instead of returning `null`, and
can be shut down.

→ [Redis](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Redis) ·
[Database](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Database)

## Dependency Management

- **REMOVED:** Jackson (`jackson-databind`, `jackson-annotations`) and `JacksonUtil`. It was an `api`
  dependency, so it was on your compile classpath transitively. Declare it yourself if you used it
- **REMOVED:** the Citizens, ItemsAdder and MythicMobs integrations and soft dependencies

## Java 8 floor

Every module targets Java 8 and publishes metadata saying so, with
`com.kamikazejam.kamicommon.database` as the single Java 11 exception.

→ [Java Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Java-Versions)

## Deprecated API Cleanup

- **REMOVED:** `ModuleManager.get(Class<T>)` and `KamiPlugin.getModule(Class<M>)`. Keep your own
  reference to the instance
- **REPLACED:** the `Lang` class, by `KamiCommand.Config`
