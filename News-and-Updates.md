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
* We converted our existing code in such a way that we use even more ES6 features. This work continues as we are finishing reasearch on how to use ES6 modules to enable a few things i.e. the ability to build a distribution for Node.JS. We also realised that this is the last moment when we can do bigger infrastructure changes, so we have redesigned our approach to plugins basing it on our past experience. We are happy with the outcome and we will be concluding the research and implementation this week.
* We are working on development tools for CKEditor 5 which will ease managing all the existing repositories and scaffolding the new ones. We hope that this will speed up our daily work.

### The Data Model

* Our Tree Data Model was reviewed and merged into the master branch. 
* The transformations and deltas API is currently on review. We are working on converting the Tree Model to DOM and back which is the last piece of the puzzle.
* We have worked on implementing and then porting code and tests for Operational Transformations to our Tree Model - the outcome was merged into the master branch.
* At the same time we worked on extending `ChangeOperation` (so it is able to work with ranges spanning over multiple levels of a tree).

We are very close to finalizing all the fragments necessary to start coding something substantial like the first real features and UI. Keep your fingers crossed!