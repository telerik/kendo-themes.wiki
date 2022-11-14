All kendo-themes are written in [sass], using [scss syntax], and you need a sass compiler to compile them. We support [node-sass], [dart-sass] and [sass-embedded].

Due to the complexity of the themes, we rely on [postcss], [autoprefixer] and [postcss-calc] to properly compile them.

## Using gulp

The following setup will generate `./dist/kendo-theme.css` from source `./sass/kendo-theme.scss`.

### Compile the Themes

The steps below explain the process of manually compiling the Kendo Themes.

1. Create a `scss` file (`<FILE_NAME.scss>`) in your application in an appropriate location. 
1. Add `@import "~@progress/kendo-theme-default/dist/all.scss";` in the `<FILE_NAME>.scss` file.
1. Install the node Kendo Theme package (`npm i --save-dev @progress/kendo-theme-default`).
1. Install [gulp], [gulp-sass], [node-sass], [dart-sass], [sass-embedded], [gulp-postcss], [autoprefixer], and [postcss-calc].
1. Open the `package.json` file in your web application and inspect the version of `gulp-sass`.
1. Open the `gulpfile.js` file and replace the content with the [gulpfile.js Content](#gulpfilejs-content).
1. Based on the `gulp-sass` version (Step 5) delete/comment the parts of the `gulpfile.js` content for the irrelevant `gulp-sass` version. 
1. Set the value of `gulp.src()` function to the location of the `<FILE_NAME>.scss` file (Step 1).
1. Run the `gulp sass` CLI command.

#### gulpfile.js Content

````js
const path = require('path');
const fs = require('fs');
const gulp = require('gulp');
const postcss = require("gulp-postcss");
const autoprefixer = require("autoprefixer");
const calc = require("postcss-calc");

// with gulp-sass 4
const sass = require('gulp-sass');
sass.compiler = require('node-sass'); // use node-sass
// sass.compiler = require('sass'); // use dart-sass
// sass.compiler = require('sass-embedded'); // use sass-embedded

// with gulp-sass 5
const sass = require('gulp-sass')(require('node-sass')); // use node-sass
// const sass = require('gulp-sass')(require('sass'); // use dart-sass
// const sass = require('gulp-sass')(require('sass-embedded'); // use sass-embedded


// An importer that redirects relative URLs starting with "~" to
// `node_modules`.
function packageImporter(url) {

    // If the doesn't start with ~, return it as is.
    if (!url.startsWith('~')) {
        return null;
    }

    const nodeModules = path.resolve('./node_modules');

    // Create a new url to the correct location
    const file = path.resolve(
        nodeModules,
        url.slice(1)
    );

    return { file };
}

const postcssPlugins = [
    calc({
        precision: 10
    }),
    autoprefixer({
        overrideBrowserslist: [ '> 10%' ]
    })
];
const sassOptions = {
    precision: 10,
    outputStyle: 'expanded',
    importer: [packageImporter]
};

// Using gulp-sass 4
gulp.task('sass', function() {
    return gulp.src('./sass/**/*.scss')
        .pipe(sass.sync(sassOptions).on('error', sass.logError))
        .pipe(postcss(postcssPlugins))
        .pipe(gulp.dest('./dist'));
});

// Using gulp-sass 5
gulp.task('sass', function() {
    return gulp.src('./sass/**/*.scss')
        .pipe(sass(sassOptions).on('error', sass.logError))
        .pipe(postcss(postcssPlugins))
        .pipe(gulp.dest('./dist'));
});
````

#### Sample Content of the package.json file

````js
  "devDependencies": {
    "@progress/kendo-theme-default": "^5.11.0",
    "autoprefixer": "^10.4.13",
    "gulp": "^4.0.2",
    "gulp-postcss": "^9.0.1",
    "gulp-sass": "^5.1.0",
    "node-sass": "^7.0.3",
    "postcss-calc": "^8.2.4",
    "sass": "^1.56.0",
    "sass-embedded": "^1.55.0"
  }
````

### Notes

* We are including `/dist/all.scss`, which is a flattened single-file version of the theme for faster compilation.
* Prefixes will be generated for browsers having at least 10% market share.
* The `sassOptions.precision` setting has no effect when using dart-sass.
* there is different setup for `gulp-sass`@4.x.x and `gulp-sass`@5.x.x
* The name of the package `dart-sass` has changed to `sass`


## Using webpack

Make sure you install [style-loader], [sass-loader], [node-sass], [dart-sass], [sass-embedded], [postcss-loader], [autoprefixer] and [postcss-calc].

```scss
// assuming ./sass/kendo-theme.scss
@import "~@progress/kendo-theme-default/dist/all.scss";
```

```js
module.exports = {
    module: {
        rules: [
            {
                test: /\.scss$/i,
                use: [
                    // Creates `style` nodes from JS strings
                    'style-loader',
                    // Translates CSS into CommonJS
                    'css-loader',
                    // PostCSS
                    {
                        loader: 'postcss-loader',
                        options: {
                            precision: 10,
                            plugins: [
                                require('autoprefixer')(),
                                require('postcss-calc')()
                            ]
                        }
                    },
                    // Compiles Sass to CSS
                    {
                        loader: 'sass-loader',
                        options: {
                            implementation: require('node-sass'),
                            // implementation: require('sass'),
                            // implementation: require('sass-embedded'),
                            sassOptions: {
                                precision: 10
                            }
                        }
                    }
                ]
            }
        ]
    }
};
```

## Further reading

* [[Known issues]]
* [[Customizing themes]]
* [[Including themes in React projects]]
* [[Including themes in Angular projects]]

[sass]: https://sass-lang.com/
[scss syntax]: https://sass-lang.com/documentation/syntax
[node-sass]: https://www.npmjs.com/package/node-sass
[dart-sass]: https://www.npmjs.com/package/sass
[sass-embedded]: https://www.npmjs.com/package/sass-embedded
[postcss]: https://www.npmjs.com/package/postcss
[autoprefixer]: https://www.npmjs.com/package/autoprefixer
[postcss-calc]: https://www.npmjs.com/package/postcss-calc
[gulp]: https://www.npmjs.com/package/gulp
[gulp-sass]: https://www.npmjs.com/package/gulp-sass
[gulp-postcss]: https://www.npmjs.com/package/gulp-postcss
[style-loader]: https://www.npmjs.com/package/style-loader
[sass-loader]: https://www.npmjs.com/package/sass-loader
[postcss-loader]: https://www.npmjs.com/package/postcss-loader