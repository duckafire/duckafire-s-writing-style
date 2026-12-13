# Patch of changes

> Version: 1.0.0-rc.1

The goal of this document is to record and explain the best practice adopted by [DuckAfire][] to create *good patches of changes* — through the use of any SCM (Source Code Manager).

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC2119] [RFC8174] when, and only when, they appear in all capitals, as shown here.

## Atomicity

The process to write a patch of changes starts before the writing of its description, it starts while the next modification to a repository is being planned and ends after that its description is finished.

Therefore, planning what will be altered and ensuring the quality of the modification that will be applied are the first steps to create *good patch of changes*. Unhappily, defining how they must be done is beyond of the scope of this document.

But, it still can reaffirm an almost general consensus: **patches of changes MUST be atomic** — that is, they must contain only the minimum modifications required to achieve a *goal* (like adding a new feature or fixing a bug).

The big advantage of atomic patches of changes is the objectivity of their alterations that makes available to revert patches without manual interventions — except to resolve modification conflicts.

### A silly example about atomic patches

A fictional repository has the following JSON file:

    {
        "foo": "2c26b46b",
        "bar": "fcde2b2e",
    }

The value of `foo` must be updated to `"35bafb1c"` and the trailing comma must be removed. As these alterations are small and are in the same file, both they were grouped in the same patch of changes.

Many patches later, it becomes required to recover the old value of `foo`; reverting the patch where these modifications were save is the best solution, but it will demand that the trailing comma is manually removed again and save in a new patch — which result in more manual chore and may result in human errors. This problem would not exist if changes had been save in dedicated patches.

> Recover the old code or remove the comma manually again are not difficult tasks, but they are just **silly** examples; they represents deleted files, updated dependencies, refactored code, and more things from real world that may be hard to redo manually.

## Description

First, the big question: *what do descriptions have to describe?* The answer may be subjective, but it is clear that **description MUST not describe how the changes were done** — it is job of the patches' *diff*.

As expected, this document has its own answer to this recurrent question; **a description:**

*   **MUST explain what was changed;**

*   **MUST explain why it was changed;**

*   **MUST attribute credits to all modification authors;**

*   **SHOULD attribute credits to all non-code contributors, but only if they allow or want; and**

*   **MUST ensure that all modification authors agree with [DCO][].**

To ensure the organization of all these information, **descriptions MUST be divided in** ***context, subject, body, metadata,*** **and** ***footer*** **— both they MUST be separated with an empty line** —; like shown below:

    <context>: <subject>

    <body>

    <footer>

<!---->

    <context>: <subject>

    <body>
    
    <metadata>

    <footer>

### Contexts

(**First line of a patch's description MUST NOT have more than 50 characters of length** — because it ensures that it may be shown without ellipsis in most contexts.)

#### SCM contexts

Different SCM may be able to execute distinct operation in the source code to generate new patches of changes (like copy alterations from a previous patch to a new).

It is almost a consensus that branch merging and reversion of patches are the single operations that really need of attention in the history of patches. Because of it, this document defines one *context* to each them, as can be seen below:

*   **`merge` MUST label patches that were created as result of branch merging** — it indicates to human code reviewers that their focus must be to assess the requirement of the modifications present in the *diffs* of these patches, given that **they MUST contain only solutions to merge conflicts**; besides, it flags that the patches may be used as reference to compare the repository's state before and after the merging that created it.

*   **`revert` MUST label patches that were created as result of the reversion of all changes from a previous patch** — it indicates to human code reviewers that their focus must be to compare the *diffs* from original and current patch, and to assess if the additional alterations really were required to fix reversion conflicts; because **they MUST contain only the "reverted version" of the modifications from original patch and solutions to reversion conflicts**.

> Unlike other contexts, these influence the text content of the *subject* — more information may be found in *subject*'s section.

#### Manual contexts

These contexts are directly related with modification done by developers in the source code of the repository's product — that is, the solution purposed by a repository to resolve one or more problems (like a writing pattern or math library) —, without the use of a SCM — except to save the changes.

They were designed to be used to indicate which part of the repository will be affected by the changes; both they are listed below, in alphabetic order:

*   **`api`: MUST be used in patches which changes only affect the required data, execution performance, side effects, or returns/results of the product's public API** (the *interface* made available by a product so that the final users may use its features).

*   **`bridge`: MUST be used in patches which changes only affect required data, operations/data workflow, behaviors, execution performance, side effects, or returns/results of the ways used by a product to send/request data to/from other products** (like a data bank, payment gateway, or file system).

*   **`build`: MUST be used in patches which changes only affect the required data, operations/data workflow, behaviors, execution performance, side effects, or returns/results of build process** — it is responsible to install dependencies and compile/transpile the source code of the repository's product.

*   **`chore`: MUST be used in patches which changes do not fit in other contexts** (like modifying a `.npmignore`, improving cache use of a `Dockerfile`, or deleting an unused code excerpt).

*   **`core`: MUST be used in patches which changes only affect the operations/data workflow, behaviors, or execution performance of the repository's product, without directly modifying the execution performance of its public API or its interaction with other products.**

*   **`deploy`: MUST be used in patches which changes only affect the required data, operations/data workflow, behaviors, execution performance, side effects, or returns/results of deploy process** — it is responsible to distribute the repository's product to the final users, either sending it to a dedicated server or to a software repository.

*   **`docs`: MUST be used to patches which changes affect only meaning of information from project's documentation, either from dedicated files, [DocStrings][], or [DocBlocks][].**

*  **`style`: MUST be used in patches which changes only affect the style of the modified code, without altering — in no mean — the working of anything.** (Like replacing double quotes with single quotes in an excerpt of Python code.)

*   **`test`: MUST be used in patches which changes only affect the required data, operations/data workflow, behaviors, execution performance, side effects, or returns/results of test process** — it is responsible to test, in many ways and aspects, the repository's product.

### Subject

(**First line of a patch's description MUST NOT have more than 50 characters of length** — because it ensures that it may be shown without ellipsis in most contexts.)

#### To SCM contexts

As said early, SCM contexts influence the text content of the *subject*, it occurs of the following way:

*   **`merge`:** ***subjects*** **that contain it MUST be able to say what the changes present in the patches from the branches that will be merged do; in other words, it MUST describe what target branches — as a single entity, and not as a set of patches or a set of branches — do.**

*   **`revert`:** ***subjects*** **that contain it MUST be equal to the** ***subject*** **of the original patch; if it results in a header with more than 50 characters, the excess MUST be removed and the last three remaining characters MUST be replaced by three dots.**

#### To manual contexts

Currently, thanks to historical, economic, technical, and network factors, English-**US** is the most used human language in *programming world* and, consequently, the human language most spoken by programmers around the world, it becomes it the best option to write documentations; because of all it, **text content of** ***subject*** **SHOULD be written in well-formed English-US.**

> Using well-formed English-US helps in the attempt to ensure that non-native speakers may understand the writing without big difficulties.

In addition, ***subjects*** **MUST start with a lower case character** — because it does not start the sentence — and **it MUST NOT end with a comma, period, exclamation mark, or question mark** — because it acts as a title to descriptions.

***Subjects*** **SHOULD be able to say what the changes present in a patch do**, to it, **it MUST used the imperative mood**, because it focuses only in the act, instead to focus in the act and in who does it — besides, this mood tends to generate phrases shortest than the other moods.

### Body

*Body* is responsible to explain the reasons behind the changes contained in a patch, that is, **it MUST explain why modifications were done**.

Like *subject* — and for the same reason —, ***body*** **MUST use well-formed English-US**. In addition, **it MUST use an [objective and impersonal language][]**, because this approach prioritizes factual information and becomes it more objective.

**Their lines MUST NOT have more than: 80 characters, less the number of space characters or the sum of the length of all tabulation characters used as automatic prefix to each line, multiplied by two — with a minimum length of 40 characters.** It ensures that lines are horizontally aligned and respects the [historical terminal width maximum][], improving content legibility in almost any computer.

(So, e.g., if some SCM indents *body*'s lines with eight space characters, each line must not have more than 64 characters, because `80 - (8 * 2) = 64`; the same line limit is applied if the SCM uses two tabulations with four of length.)

#### Metadata

*Metadata* is just a simple section to attach more metadata to a patch — that may be useful in future reviews. It is formed by a collection of tags and their values, which have their own writing and using rules.

**Tag names MUST use `COBOL-CASE`, MUST be placed at line start, and MUST be suffixed by a colon** (this pattern becomes them easier to be identified), as below:

    TAG-NAME:

**Their values MUST be placed in the line immediately below them**; which may be a single value or a list of values, where:

*   **single value MUST be prefixed by two space characters**; and

*   **first line of item from list of values MUST be prefixed by a asterisk (`*`) followed by one space character, while all other lines — from the same item — MUST be prefixed by two space characters.**

By example:

    SINGLE-VALUE-TAG:  
      foo
    LIST-VALUE-TAG:
    * foo
    * bar
      stuff

**It MUST NOT have empty lines between tags** — indentation and items markup are sufficient to separate them visually.

**Tags MUST NOT be used more than once**, because it is redundant, given that list of values are attributed to tags that accept multiple values.

As said early, different tags have their own writing and using rules; both they may be found below:

*   `BASE`:

    *   **it only MUST be used when** ***context*** **is `merge`;**

    *   **its values MUST be a single value**
        **— identifier of the branch that was used as based to the merging —; and**

    *   **its lines MUST NOT have a length limit** — because it requires to standardize patches' identifiers, which is beyond of the scope of this document.

*   `TARGETS`:

    *   **it only MUST be used when** ***context*** **is `merge`;**

    *   **its values MUST be a list of values**
        **— identifiers of the branches that were merged in the *base branch* —; and**

    *   **its lines MUST NOT have a length limit** — because it requires to standardize patches' identifiers, which is beyond of the scope of this document.

*   `ORIGINAL`:

    *   **it only MUST be used when** ***context*** **is `revert`;**

    *   **its values MUST be a single value**
        **— identifier of the** ***original patch*** (the one that was reverted) **—; and**

    *   **its lines MUST NOT have a length limit** — because it requires to standardize branches' identifiers, which is beyond of the scope of this document.

### Footer

*Footer* is where the credits are given. Their information indicate what was the role of each collaborator that worked or helped in the developments of the changes of a patch. These information are organized of the following way:

    <tag>: <collaborator-name> <collaborator-email>

> Where:
>
> *   `<tag>`: indicates how a collaborator contributed to the patch of changes.
>
> *   `<collaborator-name>`: is the collaborator's name; **real name is REQUIRED, pseudonyms are forbidden.**
>
> *   `<collaborator-email>`: is the contact email of the respective collaborator; **it is REQUIRED to ensures that the collaborator may be contacted, if necessary.**

Both tags are listed below, in precedence order (**which MUST be respected in patches' descriptions**):

*   **`Suggested-by`: MAY be used for all collaborators who suggested modification(s) present in the patch without directly participating in the development process.**

*   **`Acked-by`: MAY be used for the code maintainers as a way to attest that they approve the concept, direction, and impact of the changes.**

*   **`Reviewed-by`: MAY be used for collaborators who reviewed the changes — with attention; checking technical and conventional details — and consider that they follow all applicable repository rules — without any guarantee that they will behave as expected.**

*   **`Tested-by`: MAY be used for all collaborators who tested the changes in a real or virtual environment, either manually or automatically, and consider that they work as expected in the covered scenarios — without any guarantee that they will work in all scenarios.**

*   **`Co-authored-by`: MUST be used for all collaborators who participated in the development process — except the primary patch author** — either with draft code, pair programming, providing assets (like images), etc.

*   **`Signed-off-by`: MUST be used for the author, all co-authors, and the person who submitted the patch to the target repository — as a pull request or similar — as a way to indicate that all of them have read, agreed to, and met the terms of the [DCO][] — if one of them does not agree, the alterations MUST NOT be accepted in the repository; the signing MUST NOT be done without the permission of the referred contributor.**

[duckafire]: https://duckafire.gitlab.io/pages/home
    "DuckAfire's Nest"

[docstrings]: https://en.wikipedia.org/wiki/Docstring
    "What are DocStrings?"

[docblocks]: https://handwiki.org/wiki/Docblock
    "What are DocBlocks?"

[objective and impersonal language]: https://subjectguides.york.ac.uk/academic-language/objective
    "University of York: academic language"

[historical terminal width maximum]: https://stackoverflow.com/questions/4651012/why-is-the-default-terminal-width-80-characters
    "Why is the default terminal width 80 characters?"

[dco]: https://developercertificate.org/
    "Developer Certificate of Origin"
