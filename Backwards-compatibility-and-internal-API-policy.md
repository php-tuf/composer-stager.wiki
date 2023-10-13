<!-- Modeled on https://www.drupal.org/about/core/policies/core-change-policies/bc-policy. -->

This document defines the Backwards compatibility (BC) promise, i.e., which parts of the Composer Stager codebase are considered stable and reliable APIs, and which parts client code should not rely on.

## Code API

All classes in the Composer Stager codebase are designated either public or internal:

<dl>
  <dt>Public APIs</dt>
  <dd>Public APIs are considered stable and reliable, and client code can safely depend them. They will not be changed or removed between major releases except in critical cases such as a security issue.</dd>

  <dt>Internal APIs</dt>
  <dd>Client code should avoid calling internal APIs because they might be or removed at any time without notice.</dd>
</dl>

_All classes_ in the `src` directory are tagged accordingly. _Everything else_ is implicitly considered internal.

### @api

The source code in `src/API` constitutes the public API, including interfaces, traits, and exceptions. The API layer includes no concrete implementations. Services should be injected by their interfaces using an autoloader. See [Configuring services](https://github.com/php-tuf/composer-stager#configuring-services).

### @internal

All other source code, i.e., in `src/Internal`, is considered internal. This includes, by extension, dependencies and class hierarchies. Most notably, that means that preconditions may be added or changed at any time. As long as you use a service container with autowiring enabled, such changes will be automatically applied without interruption to you. As long as you depend on interfaces, you can still replace concrete implementations and decorate preconditions.

## Translatable strings

The various "UI" strings--for labels, descriptions, and messages--are subject to the BC promise for the purpose of translatability only. Nevertheless, many of them are dynamic, and string comparison should never be used on them for conditional logic. For that, use exception classes and codes instead.

## See also

- [Library compatibility policy](https://github.com/php-tuf/composer-stager/wiki/Library-compatibility-policy)