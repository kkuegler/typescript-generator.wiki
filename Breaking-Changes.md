
For all changes see release notes on [Releases](https://github.com/Microsoft/TypeScript/releases) page.

# Unreleased

- Deprecated `declarePropertiesAsOptional` parameter. It is replaced by `optionalProperties` parameter with value `all`. See #183.
- Jackson2 modules are not discovered and loaded now. This can be turned on explicitly using `jackson2ModuleDiscovery` or modules can be specified individually using `jackson2Modules` parameter. Parameter `disableJackson2ModuleDiscovery` was effectively removed. See "Jackson2 modules" section in #183.

---
This page describes breaking changes after version 1.28.343. For older changes see [Releases](https://github.com/Microsoft/TypeScript/releases).
