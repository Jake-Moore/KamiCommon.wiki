## KamiCommon v4 Migration Guide

### Overview
- [Welcome](#welcome-to-kamicommon-v4-)

### Class Changes
- [Relocated Classes](#relocated-classes-names-preserved)
- [Renamed Classes](#renamed-classes)
- [Inter-Module Relocations](#inter-module-class-relocations)

### Breaking Changes
- [API Changes](#️-breaking-api-changes)
- [SpigotUtilSource Changes](#️-breaking-spigotutilsource-changes)
- [Command Framework Changes](#️-breaking-command-framework-changes)
- [Menu Framework Rework](#️-breaking-menu-framework-rework)

### Menu Framework Details
- [API Changes for Existing Classes](#api-changes-for-existing-classes)
- [Menu Loaders](#menu-loaders)
- [Menu Classes](#menu-classes-dedicated-menu-types)
- [SimpleMenu Changes](#simplemenu-changes)
- [Menu Events Rework](#menu-events-rework)
- [Icon Management Rework](#icon-management-rework)
- [Menu Options Rework](#menu-options-rework)
- [PaginatedMenu Changes](#paginatedmenu-changes-formerly-pagedkamimenu)

### Removals & Additions
- [API Removals](#api-removals)
- [New API Additions](#new-api-additions)

### New Features
- [Redis Channel Raw Strings](#redis-channel-usage-with-raw-strings)
- [Menu Framework Additions](#menu-framework-api-additions)
- [AbstractMenu Additions](#abstractmenu-additions)
- [AbstractMenuBuilder Additions](#abstractmenubuilder-additions)
- [Menu Additions](#menu-additions)
- [PaginatedMenu Additions](#paginatedmenu-additions)
- [CachedConfig](#added-cachedconfig)
- [New KamiPlugin APIs](#new-kamiplugin-apis)
- [Miscellaneous API Additions](#miscellaneous-api-additions)
- [Config Sequence Support](#config-sequence-support-️-read-only-️)