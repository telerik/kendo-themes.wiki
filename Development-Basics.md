Basics

This article describes how to setup the repo for work and its stucture.

* Setup the repo
    In order to setup the repo for work, the following steps should be followed:
        1. Download and install (globally) the latest version of [node.js](https://nodejs.org/en/download).
        2. Clone the themes repo using an [SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent);
        3. Bootstrap the repo by running `npm install` in the terminal. It will install and link all themes.
        4. In the root folder run `npm run setup`.

    The following npm commands are also available:

        - To build all themes with node-sass, run `npm run sass`. To build a particular theme only, run `npm run sass --prefix packages/{theme}`.
        
        ???? To build all swatches with node-sass, run npm run sass:swatches.
        ???? To build all themes with dart-sass, run npm run dart.
        ???? To build all swatches with dart-sass, run npm run dart:swatches.
        ???? To lint all themes, run npm run stylelint.

    Additional commands can be found in [package.json](https://github.com/telerik/kendo-themes/blob/develop/package.json) and [gulpfile.js](https://github.com/telerik/kendo-themes/blob/develop/gulpfile.js) files.

* Directory structure
    - [build](https://github.com/telerik/kendo-themes/tree/develop/build) -- various bash scripts
    - [lib](https://github.com/telerik/kendo-themes/tree/develop/lib) -- files which we didn't put elsewhere
    - [packages](https://github.com/telerik/kendo-themes/tree/develop/packages)
        -- theme-name
            --- docs -- per theme documentation
            --- lib/swatches -- files that are not strictly scss, swatches in json format
            --- scss -a per-component directory containing the respective styles
            Note: we mostly have aptly named direcotries, so they match component names. In few cases, however, we chose different names. For example, multicolumncombobox is a mouthful, so its directory is dropdowngrid.
            Each component directory consists of multiple files:
                --- `index` file that is the entry point for component styles. Inside, we import core files, all dependencies (for example, datepicker needs calendar) and the components layout (metrics) and theme (appearance) files.
                --- `layout` - contains the component metrics - adds styles for the layout of the component;
                --- `theme` - the appearance styles - adds color to the layout and defines the states of the component.
                --- `variables` - contains component-specific variables. They must be described as are used for generating a component-specific docs;
            Note: We list all dependencies is because we want components to be compiled standalone without the developer needing to know which component depends on which other component. However, recursive importing creates exponentially large dist files, unles handled. To workaround this limitation, we use a mixin -- import-once -- which takes care to output only once!
    - [scripts](https://github.com/telerik/kendo-themes/tree/develop/scripts) -- various javascript files
    - [tests](https://github.com/telerik/kendo-themes/tree/develop/tests) -- visual tests html and the generated images with visual previews