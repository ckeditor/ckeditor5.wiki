The CKEditor 5 codebase is divided into multiple [npm](http://npmjs.com/) packages, each developed in a separate Git repository. You can read more about the architecture in the [Architecture Overview](https://github.com/ckeditor/ckeditor5-design/wiki/Architecture-Overview). The main package is [ckeditor5](https://github.com/ckeditor/ckeditor5) which installs all project dependencies and various development-related resources such as:

* the compiler,
* the bundler (currently there's only [Rollup bundler](https://github.com/ckeditor/ckeditor5-dev-bundler-rollup)),
* the testing environment setup,
* other development tools (simplifying the maintenance of multiple Git repositories).

The CKEditor 5 code [uses multiple ECMAScript 6+ features](https://github.com/ckeditor/ckeditor5-design/wiki/Coding) including ES6 modules which are not yet supported by any browser. Because of this and the multi-package architecture, the compilation process had to be introduced.

## Requirements

In order to start developing CKEditor 5 you will require:

* [Node.js](https://nodejs.org/en/) >= 6.0.0
* npm >= 3.0.0 (comes together with Node.js)
* [Git](https://git-scm.com/)

## Setting Up CKEditor Development Environment

First, you need to install [gulp](http://gulpjs.com/) (a JavaScript task runner) globally in your system, for easier use later on:

```
npm install -g gulp
```

Note: You may need to use `sudo` on Linux and Mac OS X.

Then, create a workspace directory and clone there the [main repository](https://github.com/ckeditor/ckeditor5) and install its dependencies:

```
mkdir workspace
cd workspace
git clone https://github.com/ckeditor/ckeditor5.git
cd ckeditor5
npm install
```

This may take a [while](https://github.com/npm/npm/issues/10380)...

### Compiling CKEditor

When all the dependencies are installed, you can try to compile CKEditor. In CKEditor 5 we **compile** files from multiple packages into one place. The process of concatenating and minifying these files is called "bundling" and is not covered by this article.

```
gulp compile
```

The `gulp compile` task is going to take all `ckeditor5-*` packages which it can find in the current workspace and will create a CKEditor compiled version in the `workspace/ckeditor5/build/modules/<format>/` directory:

```
(master db275dc) p@m /workspace/ckeditor5> tree -L 3 build/modules/esnext/
build/modules/esnext
├── ckeditor5
│   ├── basic-styles
│   │   ├── boldengine.js
│   │   ├── bold.js
│   │   ├── italicengine.js
│   │   └── italic.js
│   ├── core
│   │   ├── command
│   │   ├── editor
│   │   ├── feature.js
│   │   ├── keystrokehandler.js
│   │   ├── load.js
│   │   ├── plugincollection.js
│   │   └── plugin.js
│   ├── editor-classic
│   │   ├── classiceditorui.js
│   │   └── classic.js
...

78 directories, 133 files
```

Congratulations! You can now test the code.

You can also run the compiler in the watch mode, so it automatically executes every time some file changes. Just add the `--watch` parameter:

```
gulp compile --watch
```

or, shorter:

```
gulp compile -w
```

See also: [`gulp compile`](https://github.com/ckeditor/ckeditor5/wiki/Development-Workflow#gulp-compile---formats---watch) task description.

## Running Tests

In order to run tests you need to start the test server:

```
gulp tests:server --watch --coverage --files=core
```

or, shorter:

```
gulp tests:server -wc --files=core
```

This command will use the compiled editor source and run the [`ckeditor5-core`](https://github.com/ckeditor/ckeditor5-core) package's tests.

**Note:** It's not possible to run tests of all packages at once because the size of the project (the number of test files and source modules) exceeds Webpack's capabilities (it runs out of memory).

### Running Tests using `gulp test`

We've just shown you how to first compile the code and then run tests on this compilation. This requires running `gulp compile -w` and `gulp test:server -wc --files=<paths>` in parallel. This is useful when you want to be able to quickly restart the test server without having to recompile the whole project. But the easiest way to compile and test CKEditor is by using the `gulp test` task. It accepts the same parameters as `gulp test:server` but it compiles source for itself:

```
gulp test -wc --files=core
```

Is the equivalent of:

```
# First terminal:
gulp compile -w

# Second terminal:
gulp test:server -wc --files=core
```

You can read more about the [Testing Environment](./Testing-Environment).

## More

For information on how to develop CKEditor 5 packages see [Development Workflow](./Development-Workflow).