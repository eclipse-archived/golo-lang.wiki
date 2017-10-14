## Overview

This release will add features and fixes while sticking to Java 8 and ignoring compatibility with Java 9.

### Unreleased

#### Bug fixed

* Fixed #319 that allow function references to access private functions of other modules (#488)
* Fixed #471 in property methods that prevented the use of regular methods (#489)
* Fixed a bug in documentation generation when no documentation was provided for augmentations (#501)

#### New features

* Expressions can have local declarations (#485)
* Prints a warning when using deprecated java elements (#500)