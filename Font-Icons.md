This article demonstrates the workflow for updating the Web Font Icons from the Kendo UX repository.

## Adding New Font Icons

To add new font icons:

1. Clone [the Kendo UX repository](https://github.com/telerik/kendo-ux).
1. Copy only [the WebComponentIcons.ttf](https://github.com/telerik/kendo-ux/blob/master/web-components-icons/font/fonts/WebComponentsIcons.ttf) from the `/kendo-ux/web-components-icons/font/fonts` folder and replace the existing file in `kendo-themes/packages/default/scss/common/font/` folder.
1. Execute the `npm run embed-assets` task from the `kendo-themes/packages/default` theme folder to generate the font SCSS mappings.
1. Register the new icons in the `kendo-themes/packages/default/scss/common/_icons.scss`.