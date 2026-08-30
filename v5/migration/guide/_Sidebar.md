## KamiCommon v5 Migration Guide

### Overview
- [Welcome](#welcome-to-kamicommon-v5-)

### Class Changes
- [Relocated Classes](#relocated-classes-names-preserved)
- [Renamed Classes](#renamed-classes)
- [Internal Dependencies Changes](#internal-dependencies-changes)

### Removals
- [Removed APIs](#removed-apis)
- [Removals from Prior Deprecations](#removals-from-prior-deprecations)

### Breaking Changes
- [NMS Changes](#️-breaking-nms-changes)
- [Redis Changes](#️-breaking-redis-changes)
- [KamiConfig Changes](#️-breaking-kamiconfig-changes)
- [Command System Paging Changes](#️-breaking-command-system-paging-changes)
- [Menu Framework Changes](#️-breaking-menu-framework-changes)
- [KamiCommand Changes](#️-breaking-kamicommand-changes)
- [ConfigObserver Changes](#️-breaking-configobserver-changes)
- [CachedConfig Changes](#️-breaking-cachedconfig-changes)
- [AbstractSubsystem Abstraction Changes](#️-breaking-changes-from-abstractsubsystem-abstraction)
- [IBuilder & ItemBuilder Changes](#️-breaking-ibuilder-and-itembuilder-changes)
    - [APIs Using IBuilder](#️-breaking-kamicommon-apis-that-consumed-ibuilder)
- [MenuIconModifier Changes](#️-breaking-menuiconmodifier-interface-changes)
- [Integration Removals](#️-breaking-integration-removals)

### After alpha.20
- [Changes after 5.0.0-alpha.20](#changes-after-500-alpha20)

### Pre-Release Change Guides
(Guides for changes made in pre-release versions within v5)
- [v5.0.0-alpha.17](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide-alpha.17)
- [v5.0.0-alpha.20 → 5.0.0](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Migration-Guide-alpha.20-to-5.0.0)

### Back to
- [v5 Home](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Getting-Started)
- [All v5 pages](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Getting-Started#where-to-go-next)
