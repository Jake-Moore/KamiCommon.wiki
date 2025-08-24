# Welcome to KamiCommon v5 🚀

This guide will help you learn more about the changes in KamiCommon v5, and how to make use of them.

> **Note:** This is not a migration guide. If you are looking to migrate from v4 to v5, please refer to the [v5 Migration Guide](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide).
> **Note:** This is not a new API guide. If you are looking for New APIs, please refer to the [v5 New APIs](https://github.com/Jake-Moore/KamiCommon/wiki/v5-New-APIs).

TODO()

## KamiCommand
### Label Passthrough
TODO()
- TODO execute method updated to pass through label
- TODO CommandContext adds getLabel()

### Permissions!
v5 introduces a small change to make use of the Brigadier command API that Paper uses.  
The `KamiCommonBukkitCommand` internal class (which is the core `Command` implementation) now supports permissions!  
- In this command constructor, the system will now attempt to apply a 'command permission' to the command (via Brigadier).
- This permission is calculated in `KamiCommand#getBukkitCommandPermission`
    - It can be updated manually using `KamiCommand#setBukkitCommandPermission`
⚠️ IMPORTANT: This permission is calculated and set when the command is registered, after that it cannot be changed.
- This permission must be set in your command constructor. Either directory or via requirements (`RequirementHasPerm`) .

## Generics in Menu Callbacks
The following menu callbacks had their interface signature changed to include a generic type parameter for the `Menu` type:
- `MenuPostCloseCallback` → `MenuPostCloseCallback<M extends Menu<M>>`

This change grants type safety for these callbacks, allowing the specific menu type used to be known in the callback methods.

## TODO add sections for each of the other changes mentioned by migration and new api docs

---
> Last Updated: August 23, 2025, for commit 98a8f2be78fd7f3ebe5fad42b340989d54a4dfcf