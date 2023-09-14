This article describes how to setup the repo for work and its structure.

## Setup the kendo-themes repo
In order to setup the repo for work, the following steps should be followed:
1. Download and install (globally) the latest version of [node.js](https://nodejs.org/en/download).
1. Clone the themes repo.
1. Run `npm run setup` in the terminal.

## Available commands
* To build all themes with node-sass, run `npm run sass`. To build a particular theme only, run `npm run sass --prefix packages/{theme}`.
* To build all swatches with node-sass, run npm run `sass:swatches`.
* To lint all themes, run `npm run stylelint`.

Additional commands could be found in the [package.json](https://github.com/telerik/kendo-themes/blob/develop/package.json) and [gulpfile.js](https://github.com/telerik/kendo-themes/blob/develop/gulpfile.js) files.
