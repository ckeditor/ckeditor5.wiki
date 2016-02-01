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