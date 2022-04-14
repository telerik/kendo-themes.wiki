With the introduction of Kendo UI Theme Tasks ([on NPM](https://www.npmjs.com/package/@progress/kendo-theme-tasks) and [on GitHub](https://github.com/telerik/kendo-themes/tree/develop/packages/theme-tasks)), you now have the option to create color variants of the themes (swatches).

A swatch is a set of variables which customizes the appearance of the theme and is useful when creating multiple, persistent theme variations. Each theme may contain multiple swatches.

Each swatch is placed in a separate JSON config file in `packages/<THEME_NAME>/lib/swatches` folder and is defined by the [kendo-swatch json schema](https://github.com/telerik/kendo-theme-tasks/blob/develop/lib/schemas/kendo-swatch.json) part of our [kendo-theme-tasks package](https://github.com/telerik/kendo-theme-tasks). 

#  Using Swatches

###  Setting up the repository
1. Clone the [kendo-themes](https://github.com/telerik/kendo-themes) GitHub repository.
1. Install the [node-gyp](https://github.com/nodejs/node-gyp#installation) package.
1. Install the dependencies for all themes with `npm install && npm run bootstrap`.

### Compiling existing swatches

1. From the root of the repository run:

    `npm run sass:swatches`

1. Include one of the compiled CSS swatch files(`packages/<THEME_NAME>/dist/SWATCH_NAME.css`) in your project.

### Creating new swatches

1. Create a `<THEME_NAME>-<SWATCH_NAME>.json` file in the `packages/<THEME_NAME>/lib/swatches` folder.
1. Follow the already existing `(<THEME_NAME>-main.json` schema for customizing the variables- e.g [default-main.json](https://github.com/telerik/kendo-themes/blob/develop/packages/default/lib/swatches/default-main.json) swatch
1. Run `npm run sass:swatches` task from the root of the repository.
1. Include one of the compiled CSS swatch files(`packages/<THEME_NAME>/dist/SWATCH_NAME.css`) in your project.