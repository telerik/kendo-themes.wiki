With the introduction of theme-tasks ([npm](https://www.npmjs.com/package/@progress/kendo-theme-tasks), [repo](https://github.com/telerik/kendo-themes/tree/develop/packages/theme-tasks)), we added the possibility to create color variants of the themes, or as they are colloquially known -- swatches.

Note: generally speaking, a swatch is simply a file that contains variables. As such, a swatch may customize a theme to look completely different, but for the purpose of this documentation, we'll consider it's a variables file that customizes colors.

For each theme swatch files must be placed in the respective `./scss/swatches` directory. To build all swatches, simply run `npm run swatches`.

A quick example, taken from the current material theme:

```scss
// List all variables you want to customize
// Depending on your actual case you may or may not need !default swtich
$primary-name: blue;
$secondary-name: pink;
$theme-type: light;

// Import the theme file
@import "../all.scss";
```