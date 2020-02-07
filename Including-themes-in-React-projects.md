You can include in one of two ways: by using precompiled css file or by compiling the themes from source.

## Using precompiled CSS

Each theme includes a precompiled `dist/all.css` CSS file that contains the styles for all Kendo UI components. To use theme, reference it in the `App.jsx` file of the application.

While using the precompiled css file is faster than compiling the theme from source, the approach has drawbacks: it includes CSS for components that are not used in the application; it does not provide options for theme customization through sass variables because the theme is already compiled.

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

With this setup, you can customize themes using variables. For example, you can change the primary color from orange to green with the following lines:

```scss
// Assuming ./src/sass/app.scss
$primary: green;

import '~@progress/kendo-theme-default/dist/all.scss';
```

```jsx
// Assuming ./src/App.jsx
import './sass/app.scss';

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