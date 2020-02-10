Each Kendo UI theme package includes source files of the theme, which provides options for you to modify and rebuild the theme as part of your build process. You can change the theme colors, remove the CSS of unused components, or use specific theme colors to style your application. Source files are located in the `scss` folder of the theme package.

## Customizing theme colors

To build a custom theme with theme variables, list them in a file and import the theme afterwards:

```scss
// Customize primary color
$primary: green;
// Customize font-size
$font-size: 16px;

// Customize appearance of button
$button-padding-x: 5px;
$button-padding-y: 2px;

// Import entire theme
@import '~@progress/kendo-theme-default/dist/all.scss';
```

Stackblitz example <https://stackblitz.com/edit/kendo-theme-react-custom>.

## Including only components you need

List the components you need after the variables:

```scss
// Customize primary color
$primary: green;
// Customize font-size
$font-size: 16px;

// Customize appearance of button
$button-padding-x: 5px;
$button-padding-y: 2px;

// Import only buttons
@import '~@progress/kendo-theme-default/scss/button.scss';
```

Stackblitz example <https://stackblitz.com/edit/kendo-theme-react-selected-components>.

## Further reading

* [[Default theme]]
* [[Bootstrap theme]]
* [[Material theme]]
* [[Known issues]]
* [[Compiling themes]]
* [[Including themes in React projects]]
* [[Including themes in Angular projects]]