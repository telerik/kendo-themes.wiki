You can include kendo-themes in your Ract project in one of three ways: using external link, using precompiled css file or by compiling the themes from source.

All three examples are available on stackblitz:

* <https://stackblitz.com/edit/kendo-theme-react-external-link>
* <https://stackblitz.com/edit/kendo-theme-react-precompiled-css>
* <https://stackblitz.com/edit/kendo-theme-react-from-source>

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

Each theme includes a precompiled `dist/all.css` CSS file that contains styles for all Kendo UI components. To use a theme, reference it in the `App.jsx` file of the application.

While using precompiled css file is faster than compiling themes from source, the approach has drawbacks: it includes CSS for components that are not used in the application; it does not provide options for theme customization through sass variables.

```jsx
// Assuming ./src/App.jsx
import '@progress/kendo-theme-default/dist/all.css';

import React from 'react';
import ReactDOM from 'react-dom';

import { Button as KendoButton } from '@progress/kendo-react-buttons';

class App extends React.Component {
    render() {
        return (
            <div>
                <h1>My First KendoReact App</h1>
                <KendoButton primary={true}>
                    My Button with KendoReact styles
                </KendoButton>
            </div>
        );
    }
}

ReactDOM.render(
    <App />,
    document.querySelector('my-app')
);
```

## Compiling themes from source

> Note: this feature is available with `react-scripts@2.0.0` and higher.

With this setup, you can customize the themes using variables. For example, you can change the primary color from orange to green with the following lines:

```scss
// Assuming ./src/app.scss
$primary: green;

@import '~@progress/kendo-theme-default/dist/all.scss';
```

```jsx
// Assuming ./src/App.jsx
import './app.scss';

import React from 'react';
import ReactDOM from 'react-dom';

import { Button as KendoButton } from '@progress/kendo-react-buttons';

class App extends React.Component {
    render() {
        return (
            <div>
                <h1>My First KendoReact App</h1>
                <KendoButton primary={true}>
                    My Button with KendoReact styles
                </KendoButton>
            </div>
        );
    }
}

ReactDOM.render(
    <App />,
    document.querySelector('my-app')
);
```

## Further reading

* [[Known issues]]
* [[Compiling themes]]
* [[Customizing themes]]