## September 12, 2016

[CKEditor 5 v0.2.0](http://ckeditor.com/blog/Second-Developer-Preview-of-CKEditor-5-Available) has been released. This second developer preview has been focused on refactoring the code and general project cleanup (that is why this release contains over 170 closed tickets). We began working on iteration 3\. You can read more about its scope in [Planning: Iteration 3](https://github.com/ckeditor/ckeditor5-design/issues/157).

The most important bits are:

*   The first version of the [link feature](https://github.com/ckeditor/ckeditor5-link) has been released. It has been preceded by a research on UI/UX – you can check the [discussions](https://github.com/ckeditor/ckeditor5-link/issues).  

    ![CKEditor 5 Link Feature Screenshot](https://raw.githubusercontent.com/ckeditor/ckeditor5-design/assets/0.2.0-link.jpg)
*   The [list feature](https://github.com/ckeditor/ckeditor5-list) is under development. It triggered a [nontrivial discussion about lists representation in the data model](https://github.com/ckeditor/ckeditor5-list/issues/1). The outcome was positive and we are now implementing this feature.
*   We started working on [compatibility with more browsers](https://github.com/ckeditor/ckeditor5/issues/201) (so far we tested the editor only in Chrome).
*   We are constantly working on bringing documentation to life. We are about to merge a pull request with the initial version of [documentation builder](https://github.com/cksource/docs-builder/pull/6) – a tool which we will use to compile a website with all kinds of resources (samples, guides, API docs, etc.).

## August 11, 2016

CKEditor 5 v0.2.0 was released. This is the second developer preview of the new CKEditor 5. This iteration included over 170 tickets closed and was focused mainly on some architecture changes and project cleanup.

Read more in the [CKEditor 5 v0.2.0 release blog post](http://ckeditor.com/blog/Second-Developer-Preview-of-CKEditor-5-Available).

Check the basic CKEditor 5 sample on the [GitHub.io page](https://ckeditor5.github.io/).

## July 14, 2016

CKEditor 5 v0.1.0 was officially released. This is the first developer preview of the new CKEditor 5, and the first demo-able version.

Read more in the [CKEditor 5 v0.1.0 release blog post](http://ckeditor.com/blog/First-Developer-Preview-of-CKEditor-5-Available).

Check the basic CKEditor 5 sample on the [GitHub.io page](https://ckeditor5.github.io/).

## July 8, 2016

During the last two weeks we've closed all remaining tickets in 0.1.0 and we're preparing for the first release:

![0.1.0 milestone – 403 tickets closed](https://raw.githubusercontent.com/ckeditor/ckeditor5-design/assets/0.1.0-milestone.png)

On the final straight we've worked on most important stability issues, some API improvements and a couple new features:

* In the [engine](https://github.com/ckeditor/ckeditor5-engine):
 * A [new version of history and undo](https://github.com/ckeditor/ckeditor5-engine/issues/410) has landed (with a series of related issues – [1](https://github.com/ckeditor/ckeditor5-undo/issues/8), [2](https://github.com/ckeditor/ckeditor5-typing/issues/7), [3](https://github.com/ckeditor/ckeditor5-engine/issues/443), [4](https://github.com/ckeditor/ckeditor5-undo/issues/7), [5](https://github.com/ckeditor/ckeditor5-undo/issues/6), [6](https://github.com/ckeditor/ckeditor5-undo/issues/2) and [7](https://github.com/ckeditor/ckeditor5-undo/issues/13)). Yep, it was a big refactoring, which resulted in a first stable undo/redo feature.
 * [`TreeWalker` for the view](https://github.com/ckeditor/ckeditor5-engine/issues/255) has been introduced.
 * [`Selection` has been split into `Selection` and `LiveSelection`](https://github.com/ckeditor/ckeditor5-engine/issues/329) what allowed to fix [delete's feature integration with undo](https://github.com/ckeditor/ckeditor5-delete/issues/10).
* In the [UI library](https://github.com/ckeditor/ckeditor5-ui):
 * A [new utility to extend templates](https://github.com/ckeditor/ckeditor5-ui/issues/3) was implemented. We also took a chance to improve the code by decoupling the [`View`](https://github.com/ckeditor/ckeditor5-ui/blob/master/src/view.js) and [`Template`](https://github.com/ckeditor/ckeditor5-ui/blob/master/src/template.js) classes.
 * The existing UI components were refactored to [apply the MVVM pattern more consistently](https://github.com/ckeditor/ckeditor5-ui/issues/26). This allowed to close a few more issues at once.
* In the [core](https://github.com/ckeditor/ckeditor5):
 * We created a [first bundler for CKEditor](https://github.com/ckeditor/ckeditor5/issues/187). It integrates [Rollup.js](http://rollupjs.org/) – an ES6 modules bundler that produces highly optimal results. Integration with other bundlers, such as [Webpack](https://webpack.github.io/) will be created later.
 * We created a [tool to execute certain tasks on all CKEditor repositories](https://github.com/ckeditor/ckeditor5/pull/225). This will help significantly with repetitive tasks such as releasing, updating repeated files (e.g. [code style fixes](https://github.com/ckeditor/ckeditor5/issues/149)).

Since 0.1.0 is coming to an end, we also worked on defining the next iterations. You can read more about the [proposed release model](https://github.com/ckeditor/ckeditor5/issues/24#issuecomment-229708806).

## June 22, 2016

During the last month we focused on bringing the first real editor instance to life. We made a lot of refactoring and significant architecture changes on our way there, since we are constantly focused on keeping the technical debt at the lowest possible level.

The effort paid off and we were able to present a working CKEditor 5 to the entire CKSource team on the [10 year anniversary meetup held in Warsaw](https://cksource.com/blog/CKSource%E2%80%8A%E2%80%94%E2%80%8AOpen-Source-for-10-Years).

Here is the project status up to date:

*   A functional and complete [core](https://github.com/ckeditor/ckeditor5), [engine](https://github.com/ckeditor/ckeditor5-engine) and [UI](https://github.com/ckeditor/ckeditor5-ui).
*   First editor implementation – the [classic editor](https://github.com/ckeditor/ckeditor5-editor-classic).
*   Following features are available: [typing](https://github.com/ckeditor/ckeditor5-typing), [delete](https://github.com/ckeditor/ckeditor5-delete), [enter](https://github.com/ckeditor/ckeditor5-enter), [paragraph](https://github.com/ckeditor/ckeditor5-paragraph), [bold and italic](https://github.com/ckeditor/ckeditor5-basic-styles), [headings](https://github.com/ckeditor/ckeditor5-headings) and [undo](https://github.com/ckeditor/ckeditor5-undo).
*   First theme – [lark](https://github.com/ckeditor/ckeditor5-theme-lark).
*   The project has [100% code coverage](https://twitter.com/ckeditor/status/737998236355551232), complete API docs and a set of [development tools](https://github.com/ckeditor/ckeditor5/wiki/Development-Environment).

We also defined the first milestone – 0.1.0, the first demo-able version. Having all the code finished, we are now focusing on closing the most important issues (mostly bugs). We hope to finish this in about two weeks.

### CKEditor 5 Hackathon

[![CKEditor 5 Hackathon logo](https://c.cksource.com/a/1/img/blog/ckeditor5_hackathon.png)](http://ckeditor.com/blog/CKEditor-5-Hackathon)

In the meantime, we also held the first (internal) CKEditor 5 hackathon – a 2-day event during which we wanted to test the capabilities of the new engine. The results were amazing – we have been able to code proof-of-concepts of features like selective undo, editable table of contents (different view into the same model), Markdown editor, or suggestion mode.

More details, demos and source code on [CKEditor 5 hackathon repository on GitHub](https://github.com/ckeditor/ckeditor5-hackathon).

## May 16, 2016

For the last two weeks part of the team was involved in maintenance tasks, while the other part was working hard on closing the selection rendering and conversion. However, we are a few steps closer to the first milestone:

* [Converter builders](https://github.com/ckeditor/ckeditor5-engine/issues/296) were introduced. They implement a high-level API for created converters between the model and the view.
* [Utils for testing the editing view](https://github.com/ckeditor/ckeditor5-engine/issues/360) were implemented. This allowed us to simplify many existing tests and speed up testing the view.
* Two issues required by the typing feature were closed – the [diffToChanges() function](https://github.com/ckeditor/ckeditor5-utils/issues/26) and [change buffer](https://github.com/ckeditor/ckeditor5-typing/issues/5).
* Simple [DOM utils](https://github.com/ckeditor/ckeditor5-utils/issues/6) were implemented.
* [We have split the `utils.js` file into many small modules](https://github.com/ckeditor/ckeditor5-utils/issues/12).

Other than that we are close to finishing a couple of other tasks:

* [The first creator](https://github.com/ckeditor/ckeditor5-creator-classic/issues/1) is nearly on review.
* [Undo manager](https://github.com/ckeditor/ckeditor5-undo/pull/1) is on review and a [part of it was already](https://github.com/ckeditor/ckeditor5-engine/issues/389) merged.
* CKEditor 5 builder [has been modified in a way that will enable CKEditor 5 to become other project's dependency](https://github.com/ckeditor/ckeditor5/issues/145). Previously CKEditor 5 could only be built in standalone mode.

## April 26, 2016

Last week we have witnessed a big moment for the CKEditor 5 team - we have integrated together multiple pieces of [the engine](https://github.com/ckeditor/ckeditor5-engine) and everything worked just fine!

[![Wow... we've just glued together @CKEditor 5 components which we've been developing separately for the last 1.5 year and they worked! :)](https://raw.githubusercontent.com/ckeditor/ckeditor5-design/assets/tweet-screenshot-glue-all-the-things.png)](https://twitter.com/reinmarpl/status/723493243061719041)

We have been working on different parts of the engine for more than a year and a half, but we have never seen them working together in a real environment. Of course, [the code has been thoroughly tested](https://twitter.com/reinmarpl/status/720995103028994049), but we still could not be sure that we have predicted everything.

What precisely worked? The entire editing engine (except selection handling which is not ready yet). Data inserted to the model through OT-ready operations were converted to a virtual DOM representation and then rendered to the DOM. Afterwards, editing events (such as typing, deletion, etc.) which happened on the DOM were properly handled, controllers modified the model and all these changes were once again rendered (on request).

Visually the outcome looks like a very basic text editor, nevertheless we were really thrilled! :)

We have also implemented a theme and icon builder. [Part of the engine](https://twitter.com/reinmarpl/status/720976335695450112) landed on master and we began working on utilities for generating converters (the existing API is very low-level). We finished first versions of [Delete](https://github.com/ckeditor/ckeditor5-delete/pull/2) and [Enter](https://github.com/ckeditor/ckeditor5-enter/pull/6) support and started working on [typing](https://github.com/ckeditor/ckeditor5-typing/issues/1). We have also progressed on the selection handling and hope to see it ready in two weeks. Selection covers more than half of [issues left in the 0.1.0 milestone in the engine](https://github.com/ckeditor/ckeditor5-engine/milestones/0.1.0), so we may be able to create a developer demo soon!

## March 30, 2016

Last few weeks were very productive for the CKEditor 5 team:

*   We decided to split CKEditor core into [UI](https://github.com/ckeditor/ckeditor5-ui) and [Engine](https://github.com/ckeditor/ckeditor5-engine), since these two parts work interdependently of one another. We also extracted common utilities to [a separate repository](https://github.com/ckeditor/ckeditor5-utils) and moved core classes which implement the base architecture to [the main CKEditor 5 repository](https://github.com/ckeditor/ckeditor5).
*   Besides splitting, we also started to glue relevant parts together to create [an editor with all necessary pieces](https://github.com/ckeditor/ckeditor5/issues/116). From the very beginning CKEditor 5 will be able to transform not only one, but [multiple editable areas into a single editor](https://github.com/ckeditor/ckeditor5/issues/119).
*   Thanks to having it all glued together, we were able to check what we have been missing in order to run the first sample. The most important parts missing are the selection handling and conversion ([from the model to the view](https://github.com/ckeditor/ckeditor5-engine/issues/179) and [from the view to the model](https://github.com/ckeditor/ckeditor5-engine/issues/180)). We have spent the last few weeks prototyping converters to solve various cases and obtained code which is as simple as possible, yet flexible enough to solve all problems. Now we just need to polish it. This week we have also started working on the selection.
*   At the same time the first CKEditor 5 theme has been introduced as a result of [the public discussion](https://github.com/ckeditor/ckeditor5-design/issues?utf8=%E2%9C%93&q=label%3AUX+theme). Say hello to [Lark](https://github.com/ckeditor/ckeditor5-theme-lark)!

## March 1, 2016

We're continuing our work on the topics that we've started two weeks ago.

*   The [features concept](https://github.com/ckeditor/ckeditor5-design/issues/129 "Features Concept on GitHub") has been moved forward. [Commands](https://github.com/ckeditor/ckeditor5-design/issues/124 "CKEditor 5 Commands on GitHub") are defined, a first implementation of the [schema](https://github.com/ckeditor/ckeditor5-design/issues/126 "CKEditor 5 Schema on GitHub") was proposed and we got some first, very basic [UI components](https://github.com/ckeditor/ckeditor5-core/issues/209 "CKEditor 5 UI Components on GitHub").
*   The converters (from [tree model to tree view](https://github.com/ckeditor/ckeditor5-core/issues/179 "CKEditor 5 Tree Model to View on GitHub") and [back](https://github.com/ckeditor/ckeditor5-core/issues/180 "CKEditor 5 Tree Model to View on GitHub")) are the biggest and most demanding mechanisms that we currently work on. Their flexibility (or lack thereof) will strongly affect the degree of data model detachment from the "view".
*   We also worked on [allowing running the editor's test suite natively](https://github.com/ckeditor/ckeditor5/issues/84 "Running CKEditor 5 Test Suite Natively on GitHub") (without PhantomJS) in Node.js. Running a headless editor in Node.js will allow creating [server-side solutions](https://github.com/ckeditor/ckeditor5-design/issues/87 "CKEditor 5 Server-Side Solutions on GitHub") using the same API which is crucial for collaborative editing and similar features.

If you haven't yet joined the discussions around [UX, UI and themes](https://github.com/ckeditor/ckeditor5-design/issues/created_by/oleq "CKEditor 5 UX, UI and Themes Discussion on GitHub") feel free to do so! We'll be grateful for your feedback.

## February 16, 2016

Two weeks ago we closed the Tree View implementation (which is the lower part of the diagram below) along with the Tree Data model and Batches.

[![CKEditor 5 Architecture Slide](http://c.cksource.com/a/1/img/blog/CKEditor5ArchitectureSlides(1).png)](http://c.cksource.com/a/1/img/blog/CKEditor5ArchitectureSlides(1).png "CKEditor 5 Architecture Slide")

We also finished working on other pieces of the puzzle, namely the Position Mapper and some basic data processors. We started working on the [Converters](https://github.com/ckeditor/ckeditor5-design/issues/125 "CKEditor 5 Converters Issue") and prototyping [first features](https://github.com/ckeditor/ckeditor5-design/issues/129 "CKEditor 5 First Features Issue"), which also triggered discussions about [commands](https://github.com/ckeditor/ckeditor5-design/issues/124 "CKEditor 5 Commands Issue") and [schema](https://github.com/ckeditor/ckeditor5-design/issues/126 "CKEditor 5 Schema Issue"). This means that in a couple of weeks the puzzle will be complete and first features will start to appear.

However, for the features to be usable we also need the UI. Therefore, we started working on the [first creators and editables](https://github.com/ckeditor/ckeditor5-core/issues/52 "CKEditor 5 First Creators and Editables Issue"), the [toolbar](https://github.com/ckeditor/ckeditor5-core/issues/209 "CKEditor 5 Toolbar Issue") and the UI library in general. We also made some improvements to the MVC framework along the road.

Other than that, we finished updating the [design wiki](https://github.com/ckeditor/ckeditor5-design/wiki "CKEditor 5 Design Wiki") (see e.g. the rewritten [Modularity](https://github.com/ckeditor/ckeditor5-design/wiki/Modularity "CKEditor 5 Modularity") and [Plugins](https://github.com/ckeditor/ckeditor5-design/wiki/Plugins "CKEditor 5 Plugins") pages and the new [Packages](https://github.com/ckeditor/ckeditor5-design/wiki/Packages "CKEditor 5 Packages") page) and made some effort to make the code [compatible with Node.js environment](https://github.com/ckeditor/ckeditor5-design/issues/87 "CKEditor 5 Compatibility with Node.js").

**We are openly discussing our design choices and we [invite you to contribute](https://medium.com/content-uneditable/designing-software-in-the-open-799cdf6e964f#.ipddzgw01 "Designing Software in the Open on Medium")!** Many topics were already linked in this post and the two missing ones are the [API for processing pipelines](https://github.com/ckeditor/ckeditor5-core/issues/200 "CKEditor 5 API for processing pipelines Issue") and the [state of inline style commands](https://github.com/ckeditor/editor-recommendations/issues/32 "CKEditor 5 State of inline style commands Issue") in the [Editor Recommendations](http://ckeditor.github.io/editor-recommendations/ "Editor Recommendations Project on GitHub") project. If you want to find out more about the Editor Recommendations project, which aims at standardizing features available across rich text editors, make sure that you [read the latest article on our Medium publication](https://medium.com/content-uneditable/the-editor-recommendations-project-6aacd0b1c4f4#.9l62n3udd "Editor Recommendations Project on Medium").

## February 1, 2016

During the last two weeks we have been able to close two major tasks and couple of less significant ones. First of all, the Tree View landed on master branch closing the lower part of [this lovely diagram](http://c.cksource.com/a/1/img/blog/CKEditor5ArchitectureSlides(1).png). 

We have also finished porting all our code to ES6 modules, which allowed us to clear the code base and to move to more productive tasks.

Other than that:

* We started [discussing UX related aspects](https://github.com/ckeditor/ckeditor5-design/issues?q=is%3Aissue+is%3Aopen+label%3AUX). Feel free to contribute.
* We begun updating the documentation (e.g. [CKEditor 5 Development Workflow](https://github.com/ckeditor/ckeditor5/wiki/Development-Workflow), [CKEditor 5 Architecture Overview](https://github.com/ckeditor/ckeditor5-design/wiki/Architecture-Overview)). Recent refactoring effort brought us some important changes, so we want to make sure that the documentation is updated as soon as possible.

## January 18, 2016

We have been working on architecture documentation regarding the data model and the UI library. We plan to publish two articles on [GitHub](https://github.com/ckeditor/ckeditor5-core) regarding these significant topics as soon as possible.  

![CKEditor 5 Architecture Slide](http://c.cksource.com/a/1/img/blog/CKEditor5ArchitectureSlides(1).png)

We were able to close a big part of a major refactoring task, which is porting the code to ES6 modules. That required significant architectural changes, but allowed us to clean up the code. The work will be continued though, because during the course of action we understood that we must introduce ES6 modules also in the tests (so far we have used them in the code). Additionally, we need to check the distribution scenarios to make sure that the library will be usable in all environments.

In the meantime, we continue to work on the rendering pipeline for the data model. This is the last huge task required to build a real editor. However, it is really big and really tricky, so it is hard to estimate how much time will be needed to close this topic.

Other than that, we are working on a couple of other small tasks including bug fixes, tests and code refactoring, as well as some improvements to the already existing code.

## December 7, 2015

During the last two weeks we were able to close most of the topics which we have mentioned in the previous biweekly.

We have finished working on the MVC architecture and part of it (module bindings) is already available in the master branch. The other part awaits the second review. We are now working on mockups of the new UI as well as the infrastructure, in which we need to implement a selection system. Our transformations and deltas API passed the review, so we are now into tree data model's change event. 

We are also working on CKEditor 5 Dev Tools, which will become a big step forward in the way we will maintain and develop CKEditor 5 in the future.

## November 23, 2015

We are currently battling on two major fronts - the basic application infrastructure and the data model.

### The Infrastructure

* After a lot of discussions we have rewritten the `Collection` class.
* We have been working on a [prototype of our MVC infrastructure](https://twitter.com/anowodzinski/status/662644065473839104). The outcome happened to be very fruitful and we finally came to a design we are now implementing. We also designed a nice syntax for binding models (it has already been implemented).
* We converted our existing code in such a way that we use even more ES6 features. This work continues as we are finishing research on how to use ES6 modules to enable a few things i.e. the ability to build a distribution for Node.JS. We also realized that this is the last moment when we can do bigger infrastructure changes, so we have redesigned our approach to plugins basing it on our past experience. We are happy with the outcome and we will be concluding the research and implementation this week.
* We are working on development tools for CKEditor 5 which will ease managing all the existing repositories and scaffolding the new ones. We hope that this will speed up our daily work.

### The Data Model

* Our Tree Data Model was reviewed and merged into the master branch. 
* The transformations and deltas API is currently on review. We are working on converting the Tree Model to DOM and back which is the last piece of the puzzle.
* We have worked on implementing and then porting code and tests for Operational Transformations to our Tree Model - the outcome was merged into the master branch.
* At the same time we worked on extending `ChangeOperation` (so it is able to work with ranges spanning over multiple levels of a tree).

We are very close to finalizing all the fragments necessary to start coding something substantial like the first real features and UI. Keep your fingers crossed!