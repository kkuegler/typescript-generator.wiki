
For all changes see release notes on [Releases](https://github.com/vojtechhabarta/typescript-generator/releases) page.

# Version 1.30.381 (2017-12-06)

- TypeScript 2.4 is required by JAX-RS application client

# Version 1.29.355 (2017-10-02)

- Deprecated `declarePropertiesAsOptional` parameter. It is replaced by `optionalProperties` parameter with value `all`. See [#183](https://github.com/vojtechhabarta/typescript-generator/pull/183).
- Jackson2 modules are not discovered and loaded now. This can be turned on explicitly using `jackson2ModuleDiscovery` parameter or modules can be specified individually using `jackson2Modules` parameter. Parameter `disableJackson2ModuleDiscovery` was effectively removed. See "Jackson2 modules" section in [#183](https://github.com/vojtechhabarta/typescript-generator/pull/183).

---
This page describes breaking changes after version 1.28.343. For older changes see [Releases](https://github.com/vojtechhabarta/typescript-generator/releases).
