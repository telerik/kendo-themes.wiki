To ensure the quality and consistency of the code when contributing to the `kendo-themes` repository, try to follow the guidelines that are listed in this article.

*  [Whenever possible, include visual tests](#include-visual-tests)
*  [Wrap all the code in modules](#wrap-all-code-in-modules)
*  [Split layout styles from theming styles](#split-layout-from-themeing-styles)
*  [Avoid using `!important`](#avoid-using-!important)
*  [Reuse identical theming code](#reuse-identical-code)
*  [Avoid overrides in derived themes](#avoid-override-in-derived-themes)
*  [Allow overrides of variables](#allow-overrides-of-variables)
*  [Use consistent variable naming](#use-consistent-variable-naming)
*  [Document variables for public use](#documnt-variables-for-public-use)

## Include Visual Tests

Whenever the styles of a component change, the build agent creates screenshots of the updated look and commits them to the repository. This allows changes to the styles to be visible directly in the Pull Request. The screenshots are created from the HTML pages inside the `tests/visual` directory.

Before changing the styles, make sure that the targeted markup exists in the test pages. If not, add it in a commit and push it. While you are fixing the issue, the build agent will submit the screenshot of the broken state. After pushing a fix, the build agent will push a display of the fixed state. This will allow reviewers to see how the theme was improved. Afterwards, all commits can be squashed into a single commit that adds the fix, test, and new screenshots.

For more information about the reasoning behind the process, [see this issue](https://github.com/telerik/kendo-theme-default/issues/720).

### Wrap All Code in Modules

All styles should be wrapped inside SASS module declarations, implemented by the `exports` mixin. For example, here is the `button/layout` module:

```scss
// scss/button/_layout.scss
@include exports("button/layout") {
    .k-button {
        border-radius: $border-radius;
    }
}
```

Module names should be unique inside a theme. If a module is included by several files, it will be added to the output CSS just once, from its first ocurrance. This allows us to list dependencies for different components, without worrying that they will be included multiple times in the output.

For example, both the Slider and Grid components require the Button module:

```scss
// --- scss/button.scss ---
@import "button/layout";

// --- scss/slider.scss ---
// dependencies
@import "button";

// slider styles
@import "slider/layout";
@import "slider/theme";


// --- scss/grid.scss ---
// dependencies
@import "button";
@import "dropdownlist";

// grid styles
@import "grid/layout";
@import "grid/theme";
```

No matter how the components are included in the customer code, the button styles will be imported first, before any slider or grid styles.

For more details, see the article [Managing dependencies in SASS](https://www.ofcodeandcolor.com/2017/01/28/managing-dependencies-in-sass/) and the [source of the `exports` mixin](packages/default/scss/mixins/core/_import-once.scss).

## Split Layout from Theming Styles

Each component directory has a minimum of `_layout.scss` and `_theme.scss`:

- `_layout.scss` adds styles for the layout of the component. Don't use color variables in this file.
- `_theme.scss` adds color to the layout and defines the states of the component.

For example:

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

## Avoid Using !important

CSS rules that use the `!important` modifier are hard to maintain and very hard to override by customer code.
Using `!important` styles should be avoided unless absolutely necessary, in favor of meaningful selectors, even if that means changes in rendering.

The exception for this rule are cases where overrides to a style can break the functionality of the component, and are easily overwritten. For example:

- The upload component uses `font: 200px monochrome` on a hidden `<input type=file>`. Changing this would break the upload functionality, but it is very easy for customers to add a rule `#my-container input { font-size: 20px; }` that breaks this.
- The grid column autofitting columns measure text through a table that needs to have `table-layout: auto` and no column widths.

Every use of `!important` must be documented with an inline comment, describing why it exists.

```scss
// from upload/_layout.scss

// font should not depend on outside styles, otherwise the upload may break
font: 170px monospace !important; // sass-lint:disable-line no-important
```

## Reuse Identical Code

It is very likely that the rules for a theme are not that different from another. You can reuse another theme by adding linking to it:

```scss
// --- packages/default/scss/button/_layout.scss (Default theme) ---
@include exports("button/layout") {
    .k-button {
        border-radius: $button-radius;
    }
}


// --- packages/material/scss/button/_layout.scss (Material theme) ---
// reuse default theme
@import "~@progress/kendo-theme-default/scss/button/layout";
```

## Avoid Overrides in Derived Themes

Try using variables to share code beween themes.

For example:

```scss
// BAD

// --- packages/default/scss/button/_layout.scss (Default theme) ---
@include exports("button/layout") {
    .k-button {
        border-radius: $button-radius;
    }
}


// --- packages/material/scss/button/_layout.scss (Material theme) ---

// reuse default theme
@import "~@progress/kendo-theme-default/scss/button/layout";

// override styles from the default theme
@include exports("button/layout/material") {
    .k-button {
        border-radius: $input-border-radius;
    }
}
```

This code will output two button rules for the Material theme. Instead, a variable that allows the button border radius to be changed can be used:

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

// change the default value of the button-border-radius variable
$button-border-radius: $input-border-radius !default;

// reuse the default theme
@import "~@progress/kendo-theme-default/scss/button/layout";
```

The new SASS variable acts as a public API of the theme, and allows the theme to be configured in the derived theme. This also gives customers more control over the theme.

## Allow Overrides of Variables

Variables should be declared with a `!default` specifier. This allows them to be overwritten by derived themes or customer code:

```scss
$widget-boder-color: red !default;
```

An exception to this rule is when a variable is used as an intermediate result when performing calculations, and its value should not be controllable by the consuming code. For example:

```scss
// public variable that can be overwritten
$icon-size: 24px !important;

// variable for easier computation
$half-icon-size: $icon-size / 2;
```

## Use Consistent Variable Naming

Use the following suffixes when naming variables, depending on their purpose:

- for backgrounds, use `-bg`
- for border colors, use `-border`
- for text colors, use `-text`

When naming variables that are specific to a component, they should be prefixed with the component name, for example `$button-border` or `$grid-selected-text`.

Avoid specific property names when naming variables. For example, `$splitter-splitbar-width` may work fine for a horizontal splitter, but makes little sense in the vertical splitter, where the same variable will set the splitbar height. Consider the following subtitutions:

- `size` instead of `width` or `height`
- `offset` instead of `margin-left`

## Document Variables for Public Use

Adding a triple-slash comment above a variable marks it as a public variable and lists it in the customization help topic.

```scss
/// The background of alternating rows.
$grid-alt-bg: fuchsia !default;
```

To group variables under a same section, use the `@group` tag:

```scss
/// The background of alternating rows.
/// @group grid
$grid-alt-bg: fuchsia !default;
```