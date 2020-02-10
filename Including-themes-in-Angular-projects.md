You can include kendo-themes in your Angular project in one of two ways: using external link or by compiling the themes from source.

The examples are available on stackblitz:

* <https://stackblitz.com/edit/kendo-theme-angular-external-link>
* <https://stackblitz.com/edit/kendo-theme-angular-precompiled-css>
* <https://stackblitz.com/edit/kendo-theme-angular-from-source>

## Using external (CDN) link

The simplest way is to paste a CDN link in the `head` element of your page. While we don't provide a CDN ourselves, a link can be extracted from [unpkg](https://unpkg.com), like so:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Including Kendo UI theme as external link</title>
    <link rel="stylesheet" href="https://unpkg.com/@progress/kendo-theme-default@latest/dist/all.css" />
</head>
<body>

    <!-- your app here -->
    
</body>
</html>
```


## Using precompiled CSS

Each theme includes a precompiled `dist/all.css` CSS file that contains the styles for all Kendo UI components. To use a theme, reference it from a scss file inside your.

While using precompiled css file is faster than compiling themes from source, the approach has drawbacks: it includes CSS for components that are not used in the application; it does not provide options for theme customization through sass variables; finally, you have to resort to importing a static css file inside a scss file.

```scss
// Assuming ./app/app.component.scss

@import '~@progress/kendo-theme-default/dist/all.css';
```

```ts
// Assuming ./app/app.component.ts
import { Component } from '@angular/core';

@Component({
    selector: 'my-app',
    template: `
        <h1>My First KendoAngular App</h1>
        <button kendoButton [primary]="true">My Button with KendoAngular styles</button>
    `,
    styleUrls: [ 'app.component.scss' ]
})
export class AppComponent {}
```

## Compiling themes from source

With this setup, you can customize the themes using variables. For example, you can change the primary color from orange to green with the following lines:

```scss
// Assuming ./app/app.component.scss
$primary: green;

@import '~@progress/kendo-theme-default/dist/all.scss';
```

```ts
// Assuming ./app/app.component.ts
import { Component } from '@angular/core';

@Component({
    selector: 'my-app',
    template: `
        <h1>My First KendoAngular App</h1>
        <button kendoButton [primary]="true">My Button with KendoAngular styles</button>
    `,
    styleUrls: [ 'app.component.scss' ]
})
export class AppComponent {}
```

## Further reading

* [[Known issues]]
* [[Compiling themes]]
* [[Customizing themes]]