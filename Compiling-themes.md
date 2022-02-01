All kendo-themes are written in [sass](https://sass-lang.com/), using [scss syntax](https://sass-lang.com/documentation/syntax), and you need a sass compiler to compile them. We support both [node-sass](https://www.npmjs.com/package/node-sass) and [dart-sass](https://www.npmjs.com/package/dart-sass).

Due to the complexity of the themes, we rely on postcss, autoprefixer and postcss-calc to properly compile them.

## Using gulp

The following setup will generate `./dist/kendo-theme.css` from source `./sass/kendo-theme.scss`.

Please note:
* we are including `/dist/all.scss`, which is a flattened single-file version of the theme for faster compilation.
* prefixes will be generated for browsers having at least 10% market share.
* `sassOptions.precision` setting has no effect when using dart-sass.
* make sure you install [gulp-sass](https://www.npmjs.com/package/gulp-sass), [node-sass](https://www.npmjs.com/package/node-sass), [dart-sass](https://www.npmjs.com/package/dart-sass), [gulp-postcss](https://www.npmjs.com/package/gulp-postcss), [autoprefixer](https://www.npmjs.com/package/autoprefixer), [postcss-calc](https://www.npmjs.com/package/postcss-calc) and [fibers](https://www.npmjs.com/package/fibers).

```scss
// assuming ./sass/kendo-theme.scss
@import "~@progress/kendo-theme-default/dist/all.scss";
```

```js
const gulp = require('gulp');
const sass = require('gulp-sass');
const postcss = require("gulp-postcss");
const autoprefixer = require("autoprefixer");
const calc = require("postcss-calc");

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

// Use node sass
sass.compiler = require('node-sass');
// Use dart-sass
// sass.compiler = require('dart-sass');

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
gulp.task('sass', function () {
    return gulp.src('./sass/**/*.scss')
        .pipe(sass.sync(sassOptions).on('error', sass.logError))
        .pipe(postcss(postcssPlugins))
        .pipe(gulp.dest('./dist'));
});
```

## Using webpack

Make sure you install [style-loader](https://www.npmjs.com/package/style-loader), [sass-loader](https://www.npmjs.com/package/sass-loader), [node-sass](https://www.npmjs.com/package/node-sass), [dart-sass](https://www.npmjs.com/package/dart-sass), [postcss-loader](https://www.npmjs.com/package/postcss-loader), [autoprefixer](https://www.npmjs.com/package/autoprefixer), [postcss-calc](https://www.npmjs.com/package/postcss-calc) and [fibers](https://www.npmjs.com/package/fibers).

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
                            // implementation: require('dart-sass'),
                            sassOptions: {
                                precision: 10,
                                // fiber: require('fibers')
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