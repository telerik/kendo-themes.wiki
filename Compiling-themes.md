All kendo-themes are written in [sass](https://sass-lang.com/), using [scss syntax](https://sass-lang.com/documentation/syntax), and you need a sass compiler to compile them. We support both [node-sass](https://www.npmjs.com/package/node-sass) and [dart-sass](https://www.npmjs.com/package/dart-sass).

Due to the complexity of the themes, we rely on postcss, autoprefixer and postcss-calc to properly compile them.

## Using gulp

The following setup will generate `./dist/kendo-theme.css` from source `./sass/kendo-theme.scss`. Note that we are including `/dist/all.scss`, which is a flattened single-file version of the theme for faster compilation.

```scss
// assuming ./sass/kendo-theme.scss
@import "../node_modules/@progress/kendo-theme-default/dist/all.scss";
```

```js
const gulp = require('gulp');
const sass = require('gulp-sass');
const postcss = require("gulp-postcss");
const autoprefixer = require("autoprefixer");
const calc = require("postcss-calc");
const Fiber = require('fibers');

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
    fiber: Fiber
};
gulp.task('sass', function () {
    return gulp.src('./sass/**/*.scss')
        .pipe(sass.sync(sassOptions).on('error', sass.logError))
        .pipe(postcss(postcssPlugins))
        .pipe(gulp.dest('./dist'));
});
```