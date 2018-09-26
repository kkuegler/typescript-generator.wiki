
For all changes see release notes on [Releases](https://github.com/vojtechhabarta/typescript-generator/releases) page.

# Version 2.7.447 (2018-09-26)

- When overriding property type using `@ApiModelProperty.dataType` annotation now `@ApiModelProperty.required` is used for determining property optionality. This means that now such properties are optional by default because default value of `required` is `false`.

# Version 2.0.400 (2018-01-07)

- Java 8 or higher is required
- Gradle plugin (typescript-generator-gradle-plugin) no longer adds dependency on `generateTypeScript` task so users had to add dependency from some task in their build files if needed, for example `build.dependsOn generateTypeScript` runs typescript-generator when `build` task is invoked ([#161](https://github.com/vojtechhabarta/typescript-generator/issues/161))

# Version 1.30.381 (2017-12-06)

- TypeScript 2.4 is required by JAX-RS application client

# Version 1.29.355 (2017-10-02)

- Deprecated `declarePropertiesAsOptional` parameter. It is replaced by `optionalProperties` parameter with value `all`. See [#183](https://github.com/vojtechhabarta/typescript-generator/pull/183).
- Jackson2 modules are not discovered and loaded now. This can be turned on explicitly using `jackson2ModuleDiscovery` parameter or modules can be specified individually using `jackson2Modules` parameter. Parameter `disableJackson2ModuleDiscovery` was effectively removed. See "Jackson2 modules" section in [#183](https://github.com/vojtechhabarta/typescript-generator/pull/183).

---
This page describes breaking changes after version 1.28.343. For older changes see [Releases](https://github.com/vojtechhabarta/typescript-generator/releases).
