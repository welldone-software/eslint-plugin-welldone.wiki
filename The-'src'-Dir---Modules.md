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

