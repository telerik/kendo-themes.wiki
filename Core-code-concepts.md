To ensure the quality and consistency of the code when contributing to the `kendo-themes` repository, try to follow certain guidelines.

## Table of Contents

*  [Include Visual Tests](#include-visual-tests)
*  [Wrap All Code in Modules](#wrap-all-code-in-modules)
*  [Split Layout from Theming Styles](#split-layout-from-themeing-styles)
*  [Avoid Using `!important`](#avoid-using-!important)
*  [Reuse Identical Code](#reuse-identical-code)
*  [Avoid Overrides in Derived Themes](#avoid-overrides-in-derived-themes)
*  [Allow Overrides of Variables](#allow-overrides-of-variables)
*  [Use Consistent Variable Naming](#use-consistent-variable-naming)
*  [Group Variables by Element](#group-variables-by-element)
*  [Document Variables for Public Use](#documnt-variables-for-public-use)

## Include Visual Tests

[More about the reasoning behind the process](https://github.com/telerik/kendo-theme-default/issues/720)

Whenever the styles of a component change, the build agent creates screenshots of the updated look and commits them to the repository. This approach allows the changes in the styles to become visible directly in the Pull Request. The screenshots are created from the HTML pages inside the `tests/visual` directory.

* Before changing the styles, make sure that the targeted markup exists in the test pages. If not, add it in a commit and push it. 

* While you are fixing the issue, the build agent will submit the screenshot of the broken state. After pushing a fix, the build agent will push a display of the fixed state which will enable reviewers to see the way in which the theme was improved. Afterwards, you can squash all commits into a single one that adds the fix, the test, and the new screenshots.

## Wrap All Code in Modules

[Managing dependencies in SASS](https://www.ofcodeandcolor.com/2017/01/28/managing-dependencies-in-sass/)<br />
[Source of the `exports` mixin](packages/default/scss/mixins/core/_import-once.scss)

* Wrap all styles inside the SASS module declarations that are implemented by the `exports` mixin. For example, the `button/layout` module:

  ```scss
  // scss/button/_layout.scss
  @include exports("button/layout") {
      .k-button {
          border-radius: $border-radius;
      }
  }
  ```

* Provide unique names for modules inside a theme. If a module is included by several files, it will be added to the output CSS just once and from its first occurrence. 

  This approach allows you to list dependencies for different components without worrying that they will be included multiple times in the output. In the following example, both the Slider and Grid components require the Button module. No matter how the components are included in the customer code, the Button styles will be imported first before any of the styles for the Slider or the Grid.

  ```scss
  // --- scss/button.scss ---
  @import "button/layout";

  // --- scss/slider.scss ---
  // dependencies
  @import "button";

  // Slider styles
  @import "slider/layout";
  @import "slider/theme";

  // --- scss/grid.scss ---
  // dependencies
  @import "button";
  @import "dropdownlist";

  // Grid styles
  @import "grid/layout";
  @import "grid/theme";
  ```

## Split Layout from Theming Styles

Each component directory contains as a minimum the `_layout.scss` and `_theme.scss` files:
- `_layout.scss`&mdash;Adds styles for the layout of the component. Don't use color variables in this file.
- `_theme.scss`&mdash;Adds color to the layout and defines the states of the component.

```scss
// _layout.scss
@include exports("colorpicker/layout") {
    .k-colorpicker {
        border-width: $input-border-size;
        border-style: solid;
    }
}

// _theme.scss
@include exports("colorpicker/theme") {
    .k-colorpicker {
        border-color: $input-border-color;
    }
}
```

Check the [Layout and Theme CSS Properties list](https://github.com/telerik/kendo-themes/wiki/Layout-and-Theme-CSS-Properties-List) for further info.

## Avoid Using `!important`

* Avoid using `!important` styles unless absolutely necessary, in favor of meaningful selectors, even if that means changes in rendering because CSS rules that use the `!important` modifier are hard to maintain and very hard to override by customer code. 

  Exceptions from this rule are acceptable only in cases where overrides of a style can break the functionality of the component and are easily overwritten. 

  For example:
  - The Upload component uses `font: 200px monochrome` on a hidden `<input type=file>`. Changing this setting will break the Upload functionality but it is very easy for users to add a `#my-container input { font-size: 20px; }` rule that handles this issue.
  - The auto-fit functionality of the Grid columns measures text through a table that needs to have `table-layout: auto` and no column widths.

* Document each use of `!important` in an inline comment and describe why it is needed.

  ```scss
  // from Upload/_layout.scss
  // Font should not depend on outside styles. Otherwise, the Upload may break.
  font: 170px monospace !important; // sass-lint:disable-line no-important
  ```

## Reuse Identical Code

It is very likely that the rules for a theme are not that different from each other. You can reuse another theme by linking to it.

```scss
// --- packages/default/scss/button/_layout.scss (Default theme) ---
@include exports("button/layout") {
    .k-button {
        border-radius: $button-radius;
    }
}

// --- packages/material/scss/button/_layout.scss (Material theme) ---
// Reuse the Default theme.
@import "~@progress/kendo-theme-default/scss/button/layout";
```

## Avoid Overrides in Derived Themes

Try using variables to share code between themes. 

The following example will output two button rules for the Material theme. Instead, you can use a variable to change the radius of the button border.

```scss
// NOT GOOD
// --- packages/default/scss/button/_layout.scss (Default theme) ---
@include exports("button/layout") {
    .k-button {
        border-radius: $button-radius;
    }
}

// --- packages/material/scss/button/_layout.scss (Material theme) ---

// Reuse the Default theme.
@import "~@progress/kendo-theme-default/scss/button/layout";

// Override styles from the Default theme.
@include exports("button/layout/material") {
    .k-button {
        border-radius: $input-border-radius;
    }
}
```

In the following example, the new SASS variable acts as a public API of the theme, allows you to configure the theme in the derived theme, and also provides users with more control over the theme.

```scss
// GOOD
// Default theme, packages/default/scss/button/_layout.scss
$button-border-radius: $border-radius !default;

@include exports("button/layout") {
    .k-button {
        border-radius: $button-border-radius;
    }
}

// Material theme, packages/material/scss/button/_layout.scss

// Change the default value of the button-border-radius variable.
$button-border-radius: $input-border-radius !default;

// Reuse the Default theme.
@import "~@progress/kendo-theme-default/scss/button/layout";
```

## Allow Overrides of Variables

Declare variables by using the `!default` specifier which will allow them to be overwritten by derived themes or customer code. For example, `$widget-boder-color: red !default;`.

Exceptions from this rule are acceptable when a variable is used as an intermediate result when performing calculations and its value must not be controllable by the consuming code. 

```scss
// Public variable that can be overwritten.
$icon-size: 24px !important;

// Variable for an easier computation.
$half-icon-size: $icon-size / 2;
```

## Use Consistent Variable Naming

* When you name variables and depending on their purpose, use the following suffixes:
  - `-bg`&mdash;For backgrounds.
  - `-border`&mdash;For border colors.
  - `-text`&mdash;For text colors.

* When you name variables that are specific to a component, prefix them with the component name&mdash;for example, `$button-border` or `$grid-selected-text`.

* Avoid specific property names when naming variables. For example, `$splitter-splitbar-width` may work fine for a horizontal Splitter but makes little sense in the vertical Splitter where the same variable will set the height of the splitbar. 

  Consider the following subtitutions:
  - `size` instead of `width` or `height`
  - `offset` instead of `margin-left`

## Group Variables by Element
* Variables should be grouped by element/selector in top-to-bottom visual appearance order, starting from the variables used in the __layout.scss_ file, followed by the ones in the __theme.scss_ file, e.g:

```scss
// Toolbar main element vars

// Layout vars
$toolbar-padding-x: 8px !default;
$toolbar-padding-y: 4px !default;
// Theme vars
$toolbar-bg: #f6f6f6 !default
$toolbar-text: #656565 !default

// Toolbar button element vars

// Layout vars
$toolbar-button-padding-x: 4px !default;
$toolbar-button-padding-y: 2px !default;
// Theme vars
$toolbar-button-bg: #ff6358 !default;
$toolbar-button-text: contrast-wcag( $accent ) !default;
```


## Document Variables for Public Use

* Adding a triple-slash comment above a variable marks it as a public variable and lists it in the customization help topic.

  ```scss
  /// The background of alternating rows.
  $grid-alt-bg: fuchsia !default;
  ```

* To group variables under the same section, use the `@group` tag.

  ```scss
  /// The background of alternating rows.
  /// @group grid
  $grid-alt-bg: fuchsia !default;
  ```