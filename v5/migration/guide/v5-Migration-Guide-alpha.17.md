# Welcome to KamiCommon v5 (alpha 17) 🚀

This guide will help you migrate your v5 project to `5.0.0-alpha.17`. Please review the changes below to ensure a smooth transition.

> **Note:** This guide includes limited 'new api' documentation. If you are looking for all New APIs in v5, please refer to the [v5 New APIs](https://github.com/Jake-Moore/KamiCommon/wiki/v5-New-APIs).
> **Note:** This is not a summary of v5 changes. If you are looking for a summary of changes, please refer to the [v5 Changes Summary](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Changes-Summary).
> **Note:** This is not a comprehensive v4->v5 migration guide. If you are looking for that, please refer to the [v5 Migration Guide](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide).
> **Note:** For changes made **after** `5.0.0-alpha.20`, see [alpha.20 → 5.0.0](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide-alpha.20-to-5.0.0).

## Internal Dependencies Changes

- **REMOVED:** Citizens Plugin API
    - The Citizens integration has been removed, and this API no longer relies on or uses any Citizens classes.
    - This includes the removal of the `Citizens` soft plugin dependency
- **REMOVED:** ItemsAdder Plugin API
    - The ItemsAdder integration has been removed, and this API no longer relies on or uses any ItemsAdder classes.
    - This includes the removal of the `ItemsAdder` soft plugin dependency
- **REMOVED:** MythicMobs Plugin API
    - The MythicMobs integration has been removed, and this API no longer relies on or uses any MythicMobs classes.
    - This includes the removal of the `MythicMobs` soft plugin dependency

## Removed APIs

- **REMOVED:** Class `com.kamikazejam.kamicommon.item.IAItemBuilder` (from `spigot-utils`)
    - The ItemsAdder integration is no longer available
    - See the Javadoc class comment on `ItemBuilder` for recommendations on integrating with ItemsAdder
- **REMOVED:** Method `ConfigurationSection#setItemBuilder(String key, IBuilder builder)`
    - This method was always an alias for `setItemStack(String key, ItemStack item)` and has been removed for clarity
    - Use `setItemStack(String key, ItemStack item)` instead after building your `ItemStack` with `ItemBuilder`
- **REMOVED:** Method `ConfigurationSection#getItemBuilder(String key)`
    - This method was always an alias that wrapped `getItemStack(String key)` into an `ItemBuilder` and has been removed for clarity
    - Use `new ItemBuilder(ItemStack)` instead with the `ItemStack` returned from `getItemStack(String key)`

## ⚠️ BREAKING IBuilder and ItemBuilder Changes
Version `5.0.0-alpha.17` introduces breaking changes to the `IBuilder` interface and the `ItemBuilder` class.  

These changes were inspired by the new [Paper Data Component API](https://docs.papermc.io/paper/dev/data-component-api/) which has its own Prototype/Patch model.  
These breaking changes implemented a similar prototype/patch model inside of `ItemBuilder`.  

**CONSTRUCTORS:** The constructors for `ItemBuilder` have been reworked and simplified:
- **REMOVED:** `ItemBuilder()`
    - This was private in v4, so no consumer called it directly. You now construct from a prototype
      `ItemStack`, an `XMaterial` or a `Material`
- **RELOCATED:** `ItemBuilder(ConfigurationSection)`
    - Use static method `ItemBuilder.load(ConfigurationSection)` instead
- **REMOVED:** `ItemBuilder(ConfigurationSection, @Nullable OfflinePlayer)`
    - `OfflinePlayer` param was being used to set the skull owner, this can be done on your own after building the `ItemBuilder`
    - Use `ItemBuilder.load(ConfigurationSection).setSkullOwner(OfflinePlayer.getName())` instead
- **RELOCATED:** `ItemBuilder(XMaterial, ConfigurationSection)`
    - Use static method `ItemBuilder.load(XMaterial, ConfigurationSection)` instead
- **REMOVED:** `ItemBuilder(XMaterial, ConfigurationSection, @Nullable OfflinePlayer)`
    - `OfflinePlayer` param was being used to set the skull owner, this can be done on your own after building the `ItemBuilder`
    - Use `ItemBuilder.load(XMaterial, ConfigurationSection).setSkullOwner(OfflinePlayer.getName())` instead
- **RELOCATED:** `ItemBuilder(ItemStack, ConfigurationSection)`
    - Use static method `ItemBuilder.load(ItemStack, ConfigurationSection)` instead
- **REMOVED:** `ItemBuilder(ItemStack, ConfigurationSection, @Nullable OfflinePlayer)`
    - `OfflinePlayer` param was being used to set the skull owner, this can be done on your own after building the `ItemBuilder`
    - Use `ItemBuilder.load(ItemStack, ConfigurationSection).setSkullOwner(OfflinePlayer.getName())` instead
- **REMOVED:** `ItemBuilder(XMaterial, short damage)`
    - This legacy constructor for creating pre-1.13 items has been removed.
    - Create the desired legacy `ItemStack` variant and use the `ItemBuilder(ItemStack)` constructor instead
- **REMOVED:** `ItemBuilder(XMaterial, int amount)`
    - This helper constructor was removed for clarity, as the amount can be set with `#setAmount(int)` after creation
    - Replace with `new ItemBuilder(XMaterial).setAmount(int)` instead
- **REMOVED:** `ItemBuilder(XMaterial, int amount, short damage)`
    - This legacy constructor for creating pre-1.13 items has been removed.
    - Create the desired legacy `ItemStack` variant and then use `new ItemBuilder(ItemStack).setAmount(int)`
- **REMOVED:** `ItemBuilder(ItemStack, boolean clone)`
    - This helper constructor was removed for clarity, as the user can clone the stack themselves before passing it in if desired
    - Replace with `new ItemBuilder(itemStack.clone())` if you want to clone the stack before passing it in

Efforts were made to keep the `ItemBuilder` class and its methods as close to backwards compatible as possible, but there are still breaking changes:
- `IBuilder` reworked from an abstract class to a sealed **interface** `IBuilder<T extends IBuilder<T>>`
    - Only permits the `ItemBuilder` class to implement it
- **REMOVED:** Class `IAItemBuilder` (and all references to it)
    - The ItemsAdder integration is no longer available
    - See the Javadoc class comment on `ItemBuilder` for recommendations on integrating with ItemsAdder
- **REMOVED:** Type/Material/Base Mutability
    - REMOVED: `#setMaterial(Material)`, `#setMaterial(XMaterial)`, `#setType(XMaterial)`, and `#setBase(ItemStack)`
        - The new prototype/patch model fixes the prototype `ItemStack` at construction, and offers no setter to point a builder at a different one
        - To change the `Material` of an `ItemBuilder`, you must create a new `ItemBuilder` instance with the desired `Material`
        - Helper functions exist to copy all patches into a new `ItemBuilder` instance:
            - `#cloneWithNewPrototype(...)` (overloads for `Material`, `XMaterial`, and `ItemStack`)
            - Returns a **new** instance of `ItemBuilder` with the same patches applied to the new prototype
- **REFACTORED:** `#getBase()` → `#getPrototype()`
    - The base `ItemStack` is now referred to as the prototype `ItemStack`
    - The prototype field is final and **non-null**, so which `ItemStack` a builder uses cannot change after construction
    - The `ItemStack` itself is not copied. `#getPrototype()` returns the builder's own instance, so mutating it changes every item that builder produces. Treat it as read-only, or call `#getPrototype().clone()`
- **REFACTORED:** `short getDamage()` → `int getDamage()`
    - The `ItemBuilder` damage value no longer refers to the pre-1.13 data value which was removed in the flattening
    - The damage value now refers to the actual durability damage of the item (i.e. the 1.13+ `Damageable` interface value)
    - The damage value is now an `int` to match the `Damageable` interface
    - The old logic of mutating the `ItemStack` data value to edit its variant (like wool color) has been removed
        - You will need to supply the correct `ItemStack` variant as the prototype when creating the `ItemBuilder`
- **REFACTORED:** `List<ItemFlag> getItemFlags()` → `Set<XItemFlag> getItemFlags()`
    - The `ItemBuilder` now uses the `XItemFlag` enum from `XSeries` for better cross-version compatibility
    - Returns a set instead of a list, as item flags enums are unique and unordered
- **REMOVED:** Method `#getNbtData()`
    - KamiCommon ships with the `NBT-API` as a transitive dependency, and shaded in the `spigot-jar` artifact
    - Migrate your nbt usage to apply NBT after building the `ItemStack` with `#build()`
- **REMOVED:** Method `#loadNBT(ConfigurationSection)`
    - `ItemBuilder` no longer supports handling nbt data internally, and has removed support for defining NBT in configuration sections
    - NBT will have to be added in code, or with your own config parsing
    - (This was removed due to its poor type safety, lack of flexibility, and minimal integration by users)
- **REFACTORED:** `#getUnbreakable()` → `#isUnbreakable()`
    - Renamed to follow Java boolean naming conventions, and the return type changed from `TriState` to
      `boolean`
- **REFACTORED:** `#addGlow(boolean glow)` → `#setGlow(boolean glow)`
    - Renamed to to better reflect behavior, the `#addGlow()` method has no params, while this one does
- **REMOVED:** Method `#loadTypes(ConfigurationSection)`
    - This internal method was removed completely, as the prototype/patch model gives a builder no way to change which prototype it uses
    - Use the new `ItemTypeLoader` class to load item types from configuration sections instead
    - If mutation of the prototype is needed, use the `#cloneWithNewPrototype(...)` methods to create a new instance with the desired prototype
- **REFACTORED:** `#addEnchant(XEnchantment, int)` → `#setEnchantment(XEnchantment, int)`
    - Name better reflects behavior, enchantment level is being set, not added
- **REFACTORED:** `#addEnchantments(Map<XEnchantment, Integer>)` → `#setEnchantments(Map<XEnchantment, Integer>)`
    - Name better reflects behavior, enchantment levels are being set, not added
- **REFACTORED:** `#addFlag(ItemFlag)` → `#addItemFlag(XItemFlag)`
    - Name updated for clarity of the type being used
    - Now uses `XItemFlag` from `XSeries` for better cross-version compatibility
- **REMOVED:** Method `#build(Player, int amount)`
    - Internal method that was not using the integer argument
    - Use `#build(Player)` instead for the exact same behavior
- **REMOVED:** Method `#loadClone(IBuilder)`
    - Internal method that after refactor was no longer needed
    - Use `#clone()` if you need to clone an `ItemBuilder` instance
    - Use `#cloneWithNewPrototype(...)` if you need to clone an `ItemBuilder` instance with a new prototype
- **REMOVED:** Methods `#parseMaterial(String)` and `#parseXMaterial(String)`
    - Internal methods that were not used after refactor
    - These methods just wrapped `Material.getMaterial(String)` and `XMaterial.matchXMaterial(String)` in a try-catch
    - If you need this functionality, you can mimic the behavior with your own try-catch handling

## ⚠️ BREAKING KamiCommon APIs that consumed IBuilder
In addition, some KamiCommon APIs that consumed `IBuilder`, have been updated to consume `ItemBuilder` instead:
- **REFACTORED:** Method `IPageIconsAccess#addPagedIcon(IBuilder)` → `IPageIconsAccess#addPagedIcon(ItemBuilder)`
- **REFACTORED:** Method `IPageIconsAccess#addPagedIcon(String, IBuilder)` → `IPageIconsAccess#addPagedIcon(String, ItemBuilder)`
- **REFACTORED:** Method `IMenuIconsAccess#setMenuIcon(IBuilder, int)` → `IMenuIconsAccess#setMenuIcon(ItemBuilder, int)`
- **REFACTORED:** Method `IMenuIconsAccess#setMenuIcon(IBuilder, IconSlot)` → `IMenuIconsAccess#setMenuIcon(ItemBuilder, IconSlot)`
- **REFACTORED:** Method `IMenuIconsAccess#setMenuIcon(String, IBuilder, int)` → `IMenuIconsAccess#setMenuIcon(String, ItemBuilder, int)`
- **REFACTORED:** Method `IMenuIconsAccess#setMenuIcon(String, IBuilder, IconSlot)` → `IMenuIconsAccess#setMenuIcon(String, ItemBuilder, IconSlot)`
- **REFACTORED:** Method `IMenuIconsAccess#setMenuIcon(IBuilder, int, int)` → `IMenuIconsAccess#setMenuIcon(ItemBuilder, int, int)`
- **REFACTORED:** Method `IMenuIconsAccess#setMenuIcon(String, IBuilder, int, int)` → `IMenuIconsAccess#setMenuIcon(String, ItemBuilder, int, int)`
- **REFACTORED:** Class `MenuIcon`
    - **REFACTORED:** Method `List<IBuilder> MenuIcon#getIBuilders()` → `List<ItemBuilder> MenuIcon#getItemBuilders()`
        - Backing variable was renamed for consistency, and the auto-generated getter updated accordingly
    - **REFACTORED:** Constructors that accepted `IBuilder` parameters now accept `ItemBuilder` parameters instead
    - **REFACTORED:** Methods that returned or consumed `IBuilder` parameters now return or consume `ItemBuilder` instead
- **REFACTORED:** Method `MenuHolder#setItem(int, IBuilder)` → `MenuHolder#setItem(int, ItemBuilder)`


## ⚠️ BREAKING MenuIconModifier interface Changes
The `MenuIconModifier` interface has been updated to use the new `ItemBuilder` class.  
**It also now has a requirement to return the desired `ItemBuilder` object that you wish the icon to use!!!**
- **REFACTORED:** Interface `StatefulIconModifier`
    - `void modify(IBuilder, ItemStack, Player, int)` → `ItemBuilder modify(ItemBuilder, ItemStack, Player, int)`
- **REFACTORED:** Interface `StaticIconModifier`
    - `void modify(IBuilder)` → `ItemBuilder modify(ItemBuilder)`

This change is to facilitate the use of the new prototype/patch model in `ItemBuilder`, where a builder's prototype is fixed at construction.  
Before, the interface only allowed changing patches on the existing `ItemBuilder`, but now you can return a completely new `ItemBuilder` instance with a different prototype if needed.


## ⚠️ BREAKING Integration Removals
The following integrations have been removed from KamiCommon:
- **REMOVED:** Citizens Plugin API
- **REMOVED:** ItemsAdder Plugin API
- **REMOVED:** MythicMobs Plugin API

These removals have resulted in the following breaking changes (removed APIs):
- **REMOVED:** Open Method: `AbstractSubsystem#onItemsAdderLoaded()`
    - Replace with your own bukkit event listening to `ItemsAdderLoadDataEvent` if needed
- **REMOVED:** Open Method: `AbstractSubsystem#onMythicMobsLoaded()`
    - Replace with your own onEnable trigger + event listener for `MythicReloadedEvent` if needed
- **REMOVED:** Open Method: `AbstractSubsystem#onCitizensLoaded()`
    - Replace with your own onEnable trigger + event listeners for `CitizensEnableEvent` and `CitizensReloadEvent` if needed
- **REMOVED:** Static Method: `KamiPlugin#hasItemsAdder()`
    - Replace with your own plugin manager check for the `"ItemsAdder"` plugin if needed
- **REMOVED:** Static Method: `KamiPlugin#hasCitizens()`
    - Replace with your own plugin manager check for the `"Citizens"` plugin if needed
- **REMOVED:** Static Method: `KamiPlugin#hasMythicMobs()`
    - Replace with your own plugin manager check for the `"MythicMobs"` plugin if needed

These internal methods were also removed during the refactor:
- **REMOVED:** Class `com.kamikazejam.kamicommon.subsystem.integration.CitizensIntegration`
- **REMOVED:** Class `com.kamikazejam.kamicommon.subsystem.integration.ItemsAdderIntegration`
- **REMOVED:** Class `com.kamikazejam.kamicommon.subsystem.integration.MythicMobsIntegration`
- **REMOVED:** Method `FeatureManager#onItemsAdderLoaded()`
- **REMOVED:** Method `FeatureManager#onMythicMobsLoaded()`
- **REMOVED:** Method `FeatureManager#onCitizensLoaded()`
- **REMOVED:** Method `ModuleManager#onItemsAdderLoaded()`
- **REMOVED:** Method `ModuleManager#onMythicMobsLoaded()`
- **REMOVED:** Method `ModuleManager#onCitizensLoaded()`

## New APIs
- [Updated ItemBuilder APIs](https://github.com/Jake-Moore/KamiCommon/wiki/v5-New-APIs#updated-itembuilder-apis)
    - Includes new loader class: `ItemTypeLoader`
    - Includes new method `ConfigurationSection#parseItemBuilder(String key)`


---

> Last Updated: September 1, 2025, for commit a23c4493335e7e918479c3292e9a15afd1d80e4a