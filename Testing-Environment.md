Before reading this article we recommend reading about the [Development Environment](https://github.com/ckeditor/ckeditor5/wiki/Development-Environment).

## Introduction 

The CKEditor 5 testing environment uses a pretty popular setup with [Karma](https://karma-runner.github.io), [Webpack](https://webpack.github.io/), [babel-loader](https://github.com/babel/babel-loader) and [Istanbul](https://github.com/gotwarlost/istanbul). We created a bunch of [gulp](https://github.com/gulpjs/gulp) tasks which glue all these pieces and special requirements for CKEditor together.

Each CKEditor package has its own tests suite (see e.g. the [engine's tests](https://github.com/ckeditor/ckeditor5-engine/tree/master/tests)), however, the test runner is available in the [`ckeditor5`](https://github.com/ckeditor/ckeditor5) package, which is a central development environment. The actual code of the test runner is implemented in [`ckeditor5-dev-tests`](https://www.npmjs.com/package/@ckeditor/ckeditor5-dev-tests) package and can be easily reused outside `ckeditor5`.

## Running Tests

There are two tasks which can be used to run the tests.

* `gulp test` – [compiles](./Development-Environment#compiling-ckeditor) and run the tests.
* `gulp test:server` – starts a Karma server which (by default) tests code in `./build/modules/esnext`.

Both tasks accept the same parameters:

* `--watch` (alias `-w`) – Whether to watch the files and execute tests whenever any file changes.
* `--source-map` (alias `-s`) – Whether to generate the source maps.
* `--coverage` (alias `-c`) – Whether to generate code coverage.
* `--verbose` (alias `-v`) – Allows switching on Webpack's logs. 
* `--files` – Specify tests files to run. Accepts glob. If a path doesn't end with `.js`, the `/**/*.js` suffix is automatically added. So, `--files=core` equals `--files=core/**/*.js`.
* `--browsers` – Browsers which will be used to run the tests. Defaults to `Chrome`.

### Examples

Run all tests of the `ckeditor5-core` package:

```
gulp test -c --files=core
```

Make a single run (see [Karma's options](http://karma-runner.github.io/1.0/config/configuration-file.html)) of [engine's `view` namespace](https://github.com/ckeditor/ckeditor5-engine/tree/master/tests/view) and the `bold*.js` tests in the [`ckeditor5-basic-styles`](https://github.com/ckeditor/ckeditor5-basic-styles) package:

Run and watch the [engine's `view` namespace tests](https://github.com/ckeditor/ckeditor5-engine/tree/master/tests/view) and all the tests in [`ckeditor5-typing`](https://github.com/ckeditor/ckeditor5-typing):

```
gulp test -cw --files=engine/view,typing
```

Run the `bold*.js` tests in the [`ckeditor5-basic-styles`](https://github.com/ckeditor/ckeditor5-basic-styles) package:

```
gulp test -cw --files=basic-styles/bold*.js
```

Compile the whole editor and run some tests:

```
# First terminal:
gulp compile -w

# Second terminal:
gulp test:server -c --files=engine && gulp test:server -c --files=core
```

### When To Use `gulp compile` with `gulp test:server`?

These tasks are useful when you may want to frequently change the configuration for the test runner. For instance, when working on a bug in the engine, you will want to first run just the small subset of tests for this specific bug. This is because engine has so many tests that re-running all of them on every change in any of the files will seriously load your CPU. Then, after you finished, or you simply want to check how your solution affects some other packages you will want to run their tests. 

In such a case, it's best to keep `gulp compile -w` running and just switch between (even, concurrently) test servers.

```
# First terminal
gulp compile -w

# Second terminal
gulp test:server -wc --files=engine/view

# Third terminal
gulp test:server -wc --files=typing
```

You can see this workflow in action on https://www.youtube.com/watch?v=bc54DwYahBI. (Note: the commands used on the screencast are a bit outdated.)