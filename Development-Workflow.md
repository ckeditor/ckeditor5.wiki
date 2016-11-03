CKEditor [development environment](./Development-Environment) consists of multiple NPM packages, usually kept in their own Git repositories. Enforced modularity provides a good ground for creating decoupled and extensible software, however, it requires additional tools to maintain the code.

There are three main workflows:

1. Simple integration – compiling CKEditor out of existing packages.
2. Advanced integration – creating a single or a couple CKEditor packages.
3. Core development – developing multiple core packages at the same time.

The first scenario is explained in the [Development Environment](./Development-Environment) guide.
i
The other two requires additional tools to simplify the job, because handling multiple NPM packages at the same time is cumbersome. This guide explains:

1. How to [clone the CKEditor 5 repository](#cloning-ckeditor-5-repository).
2. What's the [package development mode](#package-development-mode).
3. How to install a [package in the development mode](#installing-a-single-package-in-the-development-mode).
4. How to switch the [whole repository to the development mode](#using-all-ckeditor-5-packages-in-the-development-mode).
5. How to [create a new package](#creating-a-new-package).
6. How to [pull changes to all packages and update their dependencies](#updating-packages).
7. How to [compile and bundle whole editor into two files](#building).

There's also a detailed list of [Gulp](http://gulpjs.com/) tasks useful during the development:

1. [`gulp install --package <path|GitHub URL|name>`](#gulp-install---package-pathgithub-urlname)
2. [`gulp init`](#gulp-init)
3. [`gulp update [--npm-update]`](#gulp-update---npm-update)
4. [`gulp status`](#gulp-status)
5. [`gulp create-package`](#gulp-create-package)
6. [`gulp relink`](#gulp-relink)
7. [`gulp lint`](#gulp-lint)
8. [`gulp lint-staged`](#gulp-lint-staged)
9. [`gulp test:node`](#gulp-testnode)
10. [`gulp test:dev`](#gulp-testdev)
11. [`gulp compile [--formats] [--watch]`](#gulp-compile---formats---watch)
12. [`gulp build --config <path>`](#gulp-build---config-path)
13. [`gulp exec --task <task> [--repository <repository name>] [--include-root]`](#gulp-exec---task-task---repository-repository-name---include-root)
    13. [Available functions](#available-functions)
        13. [`bump-year`](#bump-year)
        13. [`git-commit --message <commit message>`](#git-commit---message-commit-message)
        13. [`git-push`](#git-push)
        13. [`remove-use-strict`](#remove-use-strict)
        13. [`sh --cmd <command>`](#sh---cmd-command)

## Cloning CKEditor 5 Repository

To start developing CKEditor 5 packages, first step is to clone CKEditor 5 GitHub repository. It can be done by calling:

```
git clone git@github.com:cksource/ckeditor5.git
```

Next, install all project dependencies:

```
npm install
```

At this point all packages are installed inside `node_modules` directory and can be used for building CKEditor 5. Recommended approach is to store the main CKEditor 5 repository under separate directory. It will be later referred as the `workspace` directory:

```
+---workspace
    +---ckeditor5
        +---node_modules
            +---ckeditor5-engine
            +---ckeditor5-toolbar
```

## Package Development Mode

Putting package in the development mode means that:

* it is present in `package.json` as a dependency,
* its repository is cloned into the `workspace` directory and
* it is linked (using a symbolic link) to `node_modules` inside CKEditor 5.

For instance:

```
+---workspace
    +---ckeditor5
    |   +---node_modules
    |       +---ckeditor5-engine     ---symlink-->  ../../ckeditor5-engine
    |       +---ckeditor5-toolbar  ---symlink-->  ../../ckeditor5-toolbar
    |
    +---ckeditor5-engine
    +---ckeditor5-toolbar
```

In this example both `ckeditor5-engine` and `ckeditor5-toolbar` are in the development mode. New commits can be made inside their corresponding repositories and at the same time these packages can be used in CKEditor 5 compile process.

### Note (Workarounding NPM's Limitations)

There is a problem with this approach: each package in development mode has its own `node_modules` directory with own copy of all dependencies (after running `npm install` there). Some packages will use same dependencies, so ideally these dependencies should be stored once. Example below shows a setting with one shared package:

```
+---workspace
    +---ckeditor5
    |   +---node_modules
    |       +---ckeditor5-a  ---symlink-->  ../../ckeditor5-a
    |       +---ckeditor5-b  ---symlink-->  ../../ckeditor5-b
    |       +---ckeditor5-c
    |
    +---ckeditor5-a
    |   +---node_modules
    |       +---ckeditor5-c
    |
    +---ckeditor5-b
        +---node_modules
            +--ckeditor5-c
```

In this situation `ckeditor5-c` is shared between `ckeditor5-a` and `ckeditor5-b` and is also used in CKEditor 5 repository.

Our first approach was to use `npm dedupe` command, but it [fails on symlinked directories](https://github.com/npm/npm/issues/7742). Other than that, packages in development mode need their own `devDependencies` for testing and using JSHint/JSCS. We decided (after trying several approaches [#36](https://github.com/ckeditor/ckeditor5/issues/36), [#43](https://github.com/ckeditor/ckeditor5/issues/43)) that packages in development mode will be treated as autonomous repositories and we will not depend on `npm dedupe`. Dealing with duplicated dependencies is a task for CKEditor 5 compiler. You can read more about the compiler in the [Development Environment](https://github.com/ckeditor/ckeditor5/wiki/Development-Environment) guide.

## Developing Packages

### Installing a Single Package in the Development Mode

Initial state is described in [Cloning CKEditor 5 Repository](#cloning-ckeditor-5-repository). To use a development version of a chosen package use the `gulp install` task provided in the CKEditor 5 repository. For example, let's use [`ckeditor5-engine`](https://github.com/ckeditor/ckeditor5-engine/) package in the development mode:

```
gulp install --package ckeditor/ckeditor5-engine
```

After the task is executed, `ckeditor5-engine` package will be cloned inside the workspace directory and linked to CKEditor 5 `node_modules`:

```
+---workspace
    +---ckeditor5
    |   +---node_modules
    |       +---ckeditor5-engine  ---symlink-->  ../../ckeditor5-engine
    |       +--- (...)
    |
    +---ckeditor5-engine
```

Package is now ready for further development and will be used by the CKEditor 5 builder.

**Note:** The installed package becomes CKEditor 5 repository's dependency so it is added to the `dependencies` section in the `package.json` file. You can commit this change and push it to your fork of the `ckeditor5` repository. This way you will store the configuration of your CKEditor 5 workspace.

### Using All CKEditor 5 Packages in the Development Mode

If there is a need to put all CKEditor 5 packages in the development mode, it can be done by using the `gulp init` task. This task takes all dependencies listed in `package.json` which starts with `ckeditor5-` prefix and puts them in the development mode.

### Creating a New Package

This task simplifies the process of creating a new CKEditor 5 package.

```
gulp create-package
```

Task will ask for the package name, initial version and GitHub URL. It will initialize package repository and put it in the development mode.

### Tasks Operating On All Packages In The Development Mode

These tasks operate on all packages that are currently in the development mode. This means they will be executed on packages that are present as dependencies inside `package.json` file in the main CKEditor 5 repository.

#### Git Status

To get short Git status from all repositories:

```
gulp status
```

Alias: `gulp st`.

Sample output for two packages in development mode:

```
ckeditor5-engine
## master...origin/master
ckeditor5-plugin-devtest
## master...origin/master
```

#### Updating Packages

To update Git repositories of packages in development mode:

```
gulp update
```

Alias: `gulp pull`.

This task will update workspace to configuration stored in `package.json` in main CKEditor 5 repository. It operates on each package with `ckeditor5-` prefix. If the package is already in the workspace, it will be checked out to desired branch and `git pull` will be called to download changes from a remote repository. If the package is not present in the workspace, it will be installed by using `gulp install` task. This task will also recreate symbolic links between packages (and remove unused ones).
Additionally, this task can call `npm update` in each package repository and the main CKEditor repository. This is optional since updating may take a lot of time in some cases:

```
gulp update --npm-update
```

## Building

Building consists of two steps:
* compiling - that is described in [Compiling CKEditor](https://github.com/ckeditor/ckeditor5/wiki/Development-Environment#compiling-ckeditor) and [`gulp compile` task](#gulp-compile---formats---watch),
* bundling - combines selected editor features into two files: `*.js` and `*.css`, minified versions `*.min.js` and `*.min.css` are also created.

Compiling is performed without any configuration, although bundling requires some configuration that needs to be provided to the builder.

### Bundle Configuration
To start you need a configuration file with specified editor and set of features which you want to include in the bundle. To do it you can:

* Create your own configuration file:
```javascript
// example-config-file.js
'use strict';

module.exports = {
    // Name of CKEditor constructor exposed as global variable by a bundle.
    moduleName: 'ClassicEditor',

    // Path to specified editor module.
    // It could be a path relative to `build/esnext/ckeditor5` directory e.g. `editor-classic/classic`
    // or path relative to directory where build task will be executed `./full/path/to/custom/editor`.
    //
    // Note: file extension is appended automatically.
    editor: 'editor-classic/classic',

    // Specify path where bundled editor will be saved.
    //
    // Note: This path is optional and should be relative to `config.BUNDLE_DIR`.
    path: '.',

    // The output filename. Defaults to `ckeditor`.
    fileName: 'ckeditor-classic-editor',

    // List of features.
    //
    // Note: file extension is appended automatically.
    features: [
        // It could be a plugin name only if plugin is a default CKEditor plugin.
        'paragraph',

        // It could be a path relative to `build/esnext/ckeditor5` directory.
        `typing/typing`,

        // Or it could be a path relative to directory where build task will be executed.
        './path/to/some/custom/feature',
    ],
    
    // The format of the generated bundle.
    //
    // Note: More information about [available formats](https://github.com/rollup/rollup/wiki/JavaScript-API#format)
    // you can find in Rollup.js documentation.
    format: 'iife'
};
```

* Or use one of the proposed bundle configs `build-config-*` file from `dev/bundles/`.

When you already have a configuration file you need to run build command with path to this file:
```
gulp build --config <path>
```

Example of use with one of the proposed build configs:
```
gulp build --config dev/bundles/build-config-standard.js
```

Above configuration is set as default. It means when you don't pass the `config` value, bundler will use the default configuration.

### How To Use The Bundle
Running build task creates bundled editor files in `build/dist/` directory. `ClassicEditor.js` file exposes global variable (defined by `moduleName` in configuration file) with CKEditor instance. Each plugin defined in configuration file is already registered in CKEditor instance and there is no need to set it in the editor config.

The output directory can be modified by the `path` variable in config. However, the output path will be a relative path to `build/dist/` directory. 

```HTML
<!-- Example bundle initialization -->
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <link rel="stylesheet" href="build/dist/ClassicEditor.css">
    </head>
    <body>
        <div id="editor">
            <h1>Hello!</h1>
            <p>I'm a CKEditor5 instance.</p>
        </div>

        <script src="build/dist/ClassicEditor.js"></script>
        <script>
            ClassicEditor.create( document.getElementById( 'editor' ), {
                toolbar: [ 'headings', 'bold', 'italic', 'undo', 'redo' ]
            } )
            .then( function( editor ) {
                window.editor = editor;
            } )
            .catch( function( err ) {
                console.error( err.stack );
            } );
        </script>
    </body>
</html>
```

# List of Development Tasks

## gulp install --package \<path|GitHub URL|name\>

### Task Description

Installs selected dependency in development mode. Dependency will be cloned into `workspace` directory (if it is not already), linked (using symlink) to `node_modules` and added to `package.json` inside CKEditor5 main repository.

### Examples

* when providing local path to repository on disk:

```
gulp install --package /home/user/workspace/ckeditor5-engine
```

* when providing GitHub URL - it can be either short or full URL, also with branch information:

```
gulp install --package ckeditor/ckeditor5-engine
gulp install --package https://github.com/ckeditor/ckeditor5-engine.git
gulp install --package git@github.com:ckeditor/ckeditor5-engine.git
gulp install --package ckeditor/ckeditor5-engine#branch-name
```

* when providing package name used in NPM. In this situation the task will try to reach NPM to obtain GitHub URL from package information and clone it to `workspace` directory:

```
gulp install --package ckeditor5-engine
```

### Task Steps

1. Uses either local path, GitHub URL or NPM name to recognize dependency.
1. If dependency directory does not exists - clones dependency repository into `workspace`.
1. If branch information is provided - checkout repository to desired branch.
1. Runs `npm install` inside newly created repository to install all dependencies there.
1. Links repository to `node_modules` inside CKEditor5 repository.
1. Adds dependency to `package.json` file inside CKEditor5 repository.

## gulp init

### Task Description

Installs all CKEditor 5 dependencies in the development mode. All dependencies from `ckeditor5/package.json` that starts with `ckeditor5-` prefix will be installed using the `gulp install` task.

### Examples

```
gulp init
```

### Task Steps

1. Gets all dependencies from `ckedtior5/package.json` that starts with `ckeditor5-` prefix.
1. Executes `install` task with each dependency found.

## gulp update [--npm-update]

### Task Description

Updates workspace to current configuration stored in `ckeditor5/package.json`. Fetches all branches from each origin in every repository (main and dependency). Checks out packages present in the workspace to correct branches and pulls changes from the remote repositories. If the package is not present in the workspace – installs it using `gulp install` task. Additionally, it can run `npm update` inside each dependency and main CKEditor 5 repository.

### Examples

* run without `npm update`

```
gulp update
```

* run with `npm update`

```
gulp update --npm-update
```

### Task Steps


1. Fetches all branches from each origin in main `ckeditor5` repository.
1. Gets all dependencies from `ckedtior5/package.json` that starts with `ckeditor5-` prefix.
1. If dependency's repository is already cloned in the workspace:
    1. Fetches all branches from each origin in this repository.
    1. Checks out repository to branch provided in `ckeditor5/package.json` (to `master` if no branch is provided).
    1. Pulls changes to that branch.
    1. if --npm-update was specified runs `npm update --dev` in that repository.
    1. Recreate symbolic link between dependency and  `ckeditor5/node_modules`.
1. If dependency's repository is not present in the workspace - runs `gulp install` on this dependency.
1. Removes symbolic links to dependencies that are not used in current `ckeditor5/package.json` configuration.
1. if `--npm-update` option was specified runs `npm update --dev` in main CKEditor 5 repository.

## gulp status

### Task Description

Prints repository information using `git status --porcelain -sb` command for all dependencies in development mode.

### Examples

```
gulp status
```

### Task Steps

1. Gets all dependencies from `ckedtior5/package.json` that starts with `ckeditor5-` prefix.
1. Executes `git status --porcelain -sb` for each dependency that is currently in development mode.

## gulp create-package

### Task Description

Creates a new package using provided information and installs it in the development mode.

### Example

```
gulp create-package
```

### Task Steps

1. Gathers information that will be included in the new package's `package.json`:
    1. Asks for package name.
    1. Asks for application full name.
    1. Asks for initial package version.
    1. Asks for GitHub URL.
1. Initializes Git repository in `workspace` directory by executing `git init` command.
1. Copies template files from `ckeditor5/dev/tasks/templates`, and other files needed for development:
    1. Default editor configuration: `.editorconfig`
    1. JSHint configuration files: `.jshintrc`, `tests/.jshintrc`, `dev/.jshintrc`
    1. JSCS configuration: `.jscsrc`
    1. Git attributes file: `.gitattributes`
    1. JSHint and JSCS gulp tasks: `dev/tasks/lint`
1. Updates package's `package.json` file.
1. Adds package to `ckeditor5/package.json`.
1. Commits changes in package's repository.
1. Links package directory to `ckeditor5/node_modules`.
1. Runs `npm install` inside package's directory.

## gulp relink

### Task Description

Recreates symbolic links for packages in development mode.

### Examples

```
gulp relink
```

### Task Steps

1. Gets all dependencies from `ckedtior5/package.json` that starts with `ckeditor5-` prefix.
1. Creates a symbolic link in `ckeditor5/node_modules` for each dependency that is currently in the development mode (was cloned in the `workspace` directory).

## gulp lint

### Task Description

This task is present in each `ckedtor5-*` package. It executes [JSCS](http://jscs.info/) and [JSHint](http://jshint.com/) checks on all JavaScript files in current repository. This check is based on configuration files: `.jscsrc` and `.jshintrc` that are located in repository root.

### Examples

```
gulp lint
```

## gulp lint-staged

### Task Description

This task is present in each `ckedtor5-*` package. It executes [JSCS](http://jscs.info/) and [JSHint](http://jshint.com/) checks on JavaScript files located in Git [staging area](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics#The-Three-States). This check is based on configuration files: `.jscsrc` and `.jshintrc` that are located in repository root. **This task is automatically executed before each commit to the repository**.

### Examples

```
gulp lint-staged
```

## gulp test:node

### Task Description

Runs CKEditor 5 tests under Node.js environment. It excludes UI and theme packages from testing. It can perform building process before testing when `:build` option is added or create code coverage report when `:coverage` option is used.

### Examples

```
gulp test:node
gulp test:node:build
gulp test:node:coverage
```

## gulp test

### Task Description

Runs project automated tests. Read more about the [Testing Environment](./Testing-Environment).

### Examples

Run [`ckeditor5-core`](https://github.com/ckeditor/ckeditor5-core) tests in watch mode (`-w`) and with coverage (`-c`):

```
gulp test -wc --files=core
```

Make a single run (see [Karma's options](http://karma-runner.github.io/1.0/config/configuration-file.html)) of [engine's view namespace](https://github.com/ckeditor/ckeditor5-engine/tree/master/tests/view) and the `bold*.js` tests in the [`ckeditor5-basic-styles`](https://github.com/ckeditor/ckeditor5-basic-styles) package:

```
gulp test -c --files=engine/view,basic-styles/bold*.js
```

## gulp compile [--formats] [--watch]

Takes the code from multiple `ckeditor5-*` packages and moves it to the `build/modules`, creating a proper directory structure. It is also able to convert ES6 module syntax to AMD or CommonJS. 

See also: [Compiling CKEditor](https://github.com/ckeditor/ckeditor5/wiki/Development-Environment#compiling-ckeditor).

### Examples

By default it compiles CKEditor 5 to AMD module syntax and stores it in `build/modules/amd`:
```
gulp compile
```

Output module syntax can be specified by adding `--formats` option. Each format will be placed in separate directory under `build/modules`:
```
gulp compile --formats amd
gulp compile --formats cjs
gulp compile --formats esnext
```

Multiple formats can be specified in one call:
```
gulp compile --formats amd,cjs,esnext
```

Compiler can be run in the watch mode, it will execute each time some file changes:
```
gulp compile --watch
gulp compile --formats amd,cjs,esnext --watch
```

## gulp build --config \<path\>

### Task Description

Compiles the code and bundles editor with selected features into two files. Output is placed into `build/dist/` directory.

See also: [Building](#building).

### Examples

```
gulp build --config ./dev/bundles/build-config-standard.js
```

## gulp exec --task \<task\> [--repository \<repository name\>] [--include-root]

### Task Description

Processes CKEditor 5 packages using custom functions.

#### Optional parameters

##### `--repository`

Picks specific repository to process.

```
gulp exec --task bump-year --repository ckeditor5-utils
```

##### `--include-root`

Adds root directory to the list of directories to process. At the moment this is the `ckeditor5` directory.

```
gulp exec --task bump-year --include-root
```

### Examples

* Process all workspace's directories:

```
gulp exec --task bump-year
```

* Process just `ckeditor/ckeditor5-engine`:

```
gulp exec --task bump-year --repository ckeditor5-engine
```

* Process only root directory:

```
gulp exec --task git-commit --include-root --repository ckeditor5
```

### Available functions

Functions can be found in [`ckeditor5-dev-env`](https://github.com/ckeditor/ckeditor5-dev-env/tree/master/lib/tasks/exec/functions).

#### `bump-year`

Updates the Copyright's year in all files. **Please note that year to update to is hardcoded in the task code.**

```
gulp exec --task bump-year
```

#### `git-commit --message <commit message>`

Commits changes to repository's current branch. Commit message is specified by `--message` parameter.

```
gulp exec --task git-commit --message "Updated readme."
```

#### `git-push`

Pushes repository changes to default remote.

```
gulp exec --task git-push
```

#### `sh --cmd <command>`

Runs any command in packages' directories provided by `--cmd` parameter.

```
gulp exec --task sh --cmd "npm install"
```

For some ideas on how to use this task see https://github.com/ckeditor/ckeditor5-dev-env/issues/21.