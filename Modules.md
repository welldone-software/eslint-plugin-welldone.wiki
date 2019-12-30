The `src` dir is where most of the application code resides.

We usually keep the other supporting code, such as storybook, unit, integration and ui tests outside the source directory. This keeps the `src` directory simple and small.

# Modules

Modules is a key concept to understand in order to understand the purposed file structure.

The project is separated into modules that encapsulate common functionality. Modules are defined by a directory at the root of the `src` directory, and have an `index.js` file at their root that exposes all the functionally the module exposes to other modules. More about this later.

For example:
```
src/
  app/
  shared/
  editor/
  slides/
  timeline/
  toolbar/
  toolbox/
```

## Layered archtiecture
While the structure is flat, traditionally modules are separated into layers. Names are convention based:

|Layer|Modules|
|---|---|
|Top   |app|
|Middle|toolbox, editor, slides, toolbar, player, timeline|
|Bottom|shared|

The top and bottom modules are horizontal modules (cross cutting concerns) and the middle modules are vertical modules (feature based).

## Rules of engagement

Enforced with ([welldone/modules-engagement](https://github.com/welldone-software/eslint-plugin-welldone/blob/master/lib/rules/modules-engagement.js))

The rules of engagement between modules are as follows:

* A module can only reference items in modules at the same level or at a lower level (Unidirectional flow). Note: In simple projects we allow only access to a lower level.
* Every module exposes it's functionality by explicitly exporting them from it's top level `index.js` file.
  * The exception to the rule is the shared modules which allows access at any level. For practical reasons, to avoid heavy maintenance of it's index file.

* Modules at the middle tier usually expose the following:
  * Top level Components
  * For projects with redux:
    * A single reducer
    * Externally callable action creators (`export * as actions from './actions'`)

> Note: app module items are only usable from the within the app module and from the main index.js file of the project. On the other hand, items in the shared module can be used by code in any module.

Our goal is to create self contained and autonomous chunks of code. Modules should be decoupled from each other, be it classes, function or modules. The less modules are aware of the environment in which they operate in, the better, because  it makes their dependencies very clear.

> Note: We do not separate the modules into actual npm packages for practical and technical reasons related to ease of development and tooling. However we might want to consider this approach in future.