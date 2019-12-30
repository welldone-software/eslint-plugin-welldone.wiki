At the root of project you will find some scripts and configurations files. These files are global to the project and control how the project is built, tested, linted etc.

In general you execute project development and build commands at this level e.g `npm`/`yarn` `start`, `test`, `test:watch`, or `build`

```
webpack.config.js
package.json
yarn.lock
.babelrc
.eslintrc
.gitignore
.prettierrc
```

In addition to the files, there are several directories, such as the src and __tests__ directories. This directories contain the actual code. Here is an example of several such folders:

```
.storybook/
__tests__/
cypress/
stories/
public/
src/
```

The `src` directory contains the application code which is built and deployed. The other folders  contain testing code (unit, e2e etc), storybook files, ui tests etc. This is also application code, but secondary to the `src` dir.

Also, in some cases, we keep these support files/folder inside the `src` directory, together with the source files such that they are  better encapsulated, easier to refactor and move around together.

The location of the support files and folders is determined by technicalities and finding the right balance between encapsulation and decoupling vs brevity, isolation and simplicity.

The structure of the `src` folder is the most important and we describe it in detail in the next sections.