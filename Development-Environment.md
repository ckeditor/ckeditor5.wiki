The CKEditor 5 codebase is divided into multiple [npm](http://npmjs.com/) packages, each developed in a separate Git repository. You can read more about the architecture in the [Architecture Overview](https://github.com/ckeditor/ckeditor5-design/wiki/Architecture-Overview). The main package is [ckeditor5](https://github.com/ckeditor/ckeditor5) which contains various development-related resources such as:

* the builder,
* the testing environment setup,
* other development tools (simplifying the maintenance of multiple Git repositories).

The CKEditor 5 code [uses multiple ECMAScript 6+ features](https://github.com/ckeditor/ckeditor5-design/wiki/Coding) including ES6 modules which are not yet supported by any browser. Because of this and the multi-package architecture, the building process had to be introduced.

## Requirements

In order to start developing CKEditor 5 you will require:

* [Node.js](https://nodejs.org/en/) >= 6.0.0
* npm >= 3.0.0 (comes together with Node.js)
* [Git](https://git-scm.com/)

## Setting Up CKEditor Development Environment

First, you need to install a couple of npm packages globally in your system, for easier use later on. This will be [gulp](http://gulpjs.com/) (a JavaScript task runner) and [benderjs-cli](https://github.com/benderjs/benderjs-cli) (CLI for the testing environment):

```
npm install -g gulp benderjs-cli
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

### Building CKEditor

When all the dependencies are installed, you can try to build CKEditor. In CKEditor 5, building means compiling files from multiple packages into one place. The process of concatenating and optimizing these files is called "bundling" and is not covered by this article.

```
gulp build
```

The `gulp build` task is going to take all `ckeditor5-*` packages which it can find in the current workspace and will create a CKEditor build in the `workspace/ckeditor5/dist/amd/` directory:

```
(master e38b3ab) p@m /workspace/ckeditor5> tree -L 3 dist/amd/
dist/amd/
├── ckeditor.js
├── ckeditor5
│   ├── core
│   │   ├── ckeditor.js
│   │   ├── ckeditorerror.js
│   │   ├── ...
│   │   ├── utils-diff.js
│   │   └── utils.js
│   ├── load.js
│   ├── load__cjs.js
│   ├── load__esnext.js
│   └── path.js
└── tests
    ├── _utils
    │   ├── amd.js
    │   └── utils.js
    ├── ckeditor.js
    ├── core
    │   ├── _utils
    │   ├── ckeditor.html
    │   ├── ckeditor.js
    │   ├── ...
    │   ├── ui
    │   ├── utils-diff.js
    │   ├── utils-tests
    │   └── utils.js
    ├── load.js
    ├── path.js
    └── utils-tests
        ├── amd.js
        └── createsinonsandbox.js

16 directories, 42 files
```

Congratulations! You can now test the code.

You can also run the builder in the watch mode, so it automatically executes every time some file changes. Just add the `--watch` parameter:

```
gulp build --watch
```

## Running Tests

In order to run tests you need to start the test server:

```
bender server run
```

Now, go to the browser (currently only Chrome and Firefox pass the tests due to the [ES6+ features which we do not transpile](https://github.com/ckeditor/ckeditor5-design/wiki/Coding)), open: `http://127.0.0.1:1030` and click the "play" button.

You can also run the tests directly from the console:

```
bender run -b chrome
```

This command should launch Chrome and execute tests in it.

## More

For information on how to develop CKEditor 5 packages see [Development Workflow](./Development-Workflow).