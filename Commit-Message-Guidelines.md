# Commit Message Guidelines

This article lists guidelines for creating and formatting the commit messages in Kendo UI for Angular.

## Table of Contents

* [Overview](#overview)
* [Formats](#formats)
* [Header](#header)
    * [Type](#type)
    * [Scope](#scope)
    * [Subject](#subject)
* [Body](#body)
* [Footer](#footer)
* [See Also](#see-also)

## Overview

We follow some rules as to how our Git commit messages can be best formatted in such a way that they are more readable and easy to follow when going through the project history. Moreover, we use the Git commit messages to generate the change log.ed.  This leads to **readable messages** that are easy to follow when looking through the project history. These commit messages also generate the project history.

### Commit Message Format

Each commit message consists of a **header**, a **body** and a **footer**.  The header has a special format that includes a **type**, a **scope** and a **subject**:

```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

The **header** is mandatory and the **scope** of the header is optional.

The complete first line should be less than 50 characters.

### Type

Must be one of the following:

* **docs**: Documentation only changes
* **feat**: A new feature. This will increment the theme version by 0.1
* **fix**: A bug fix. This will increment the theme version by 0.0.1
* **perf**: A code change that improves performance
* **refactor**: A code change that improves the code maintainability or internal logic, without fixing a bug or implementing a feature
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **test**: Adding missing tests cases or correcting existing tests

## Scope

The scope should be the name of the component affected.

### Subject

The subject contains a succinct description of the change:

* use the imperative present tense: "change" not "changed" nor "changes"
* don't capitalize the first letter
* no dot (.) at the end
* strive to limit the subject to 50 characters. The Github UI hides the rest of the info.

### Body

Just as in the **subject**, use the imperative, present tense: "change" not "changed" nor "changes".
The body should include the motivation for the change and contrast this with previous behavior, any related issues or support ticket numbers.

For more information, see this [guide on how to write good commit messages](https://chris.beams.io/posts/git-commit/).