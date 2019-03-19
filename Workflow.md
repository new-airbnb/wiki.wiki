# Introduction

<p align="justify">This page describes what rules a developer should stick to when working on this project. Everyone should read through this page before contributing.</p>

# Table of Content

- [Git](#Git)
- [Dev Tools](#DevTools)
- [Code Style](#CodeStyle)
- [Branching](#Branching)
- [Commits](#Commits)
- [Pull Requests](#PullRequests)
- [Issues](#Issues)
- [Tests](#Tests)

# <a name="Git"></a>Git

<p align="justify">Not surprisingly, we'll use Git for version control throughout this project, including the codebase, user stories, Wiki, and possibily API documentations. Therefore it's important that you know how to use the following git commands:</p>

- clone
- checkout
- branch
- add
- commit
- push
- reset (specifically, with the option --soft and --hard)
- stash
- pull
- fetch
- rebase
- merge

# <a name="DevTools"></a>Dev Tools

## Backend

Mac/Linux is preffered.

We'll be using the latest stable version of Python 3, i.e. 3.7.2 as of 20190210. The program will be deployed to [Heroku](https://www.heroku.com).

We'll use MongoDB as the database, provided by [mlab](https://mlab.com).

## Frontend

Bootstrap and jQuery will be used.

The layout of pages will be designed using [LayoutIt](https://www.layoutit.com).

# <a name="CodeStyle"></a>Code Style

## Comments

<p align="justify">We won't let you write comments for every single function and argument, but please write (meaningful) comments if the code block you're working on is somewhat confusing to understand.</p>

<p align="justify">TODOs in comments are allowed and encouraged. It'd be better if you can specify the issue number if there exists any that are related.</p>

<p align="justify">On the other hand, please don't just comment out a large chunk of code without leaving any explaination there. If the code is indeed useless, remove it; if it may be useful or you're not sure, discuss with your team members first. Remember, Git keeps track of all modifications made to the code, so you can safely remove anything (without deleting the last branch that contains the commit which removes the thing) and recover your code later by browsing the Git history.</p>

## Backend

<p align="justify">Use [PEP-8](https://www.python.org/dev/peps/pep-0008/) as the standard. Normally this is the default setting if you're using an IDE like PyCharm.</p>

Most important ones that will be strictly enforced when reviewing a pull request:

- indent with 4 spaces; don't use tabs
- leave a space around operators (`=`, `<`, `<=`, etc.)
- leave a space after a comma: `foo(a, b, c)`
- use underscore_style when naming variables
- use CamelStyle when naming classes
- use UPPERCASE_WITH_UNDERSCORE when naming global variables

## Frontend

<p align="justify">Here we are following the [Airbnb JavaScript code style](https://github.com/airbnb/javascript). More details will be released in the future.</p>

# <a name="Branching"></a>Branching

One of the most important things when working on a Git project is branching.

Normally, a branch is used as the release version. We'll simply use `Master` for this.

<p align="justify">Whenever you're developing a new feature or fixing a bug, you should create a new branch for it. Don't develop on Master directly, nor use a branch all along.</p>

The preferred naming scheme for new branches are:

- new feature: feature/{feature-name}. For example, `feature/support-search-position`
- bug fix: bugfix/{bug-description}. For example, `bugfix/duplicated-search-result`

<p align="justify">All pull requests should be created from branches with these kinds of names. However, you can create branches such as `prv/{your-name}/{whatever-you-want}` which serves as a private branch for you, but please don't create pull requests from this kind of branches.</p>

# <a name="Commits"></a>Commits

## Files Included

Only commit files that are meaningful for developing/deploying the project; don't commit:

- log files
- `.pyc` files
- files like `some_page.html.bak` or `some_page.html.old`
- your personal config files used for developement
- etc.

This can be easily achieved by checking the output of `git status` before creating a commit.

## Commit Messages

Write meaningful commit messages:

- describe ***why*** you're making the changes

Don't just write "updated files a, b and c"; this is already clearly shown in the commit diff.

<p align="justify">Bad examples copied from [here](https://www.codelord.net/2015/03/16/bad-commit-messages-hall-of-shame/):</p>

- "bug fix", "more work", "minor changes", "oopsie", "wtf"
- "Work on feature blah blah" x 20 commits in a row
- "Fix BUG-9284"
- "Change X constant to be 10"

Good characteristics:

- They say why you did these changes.
- They shortly describe what was done so we can effectively glance through the history and find what we need.
- They are self-contained – It’s great that you have a bug tracker, but don’t make me have to open it to understand why a commit was made.
- They are in present tense – no more "Fixing buy button disappearance on Mondays" or “Fixed buy button disappearance on Mondays". The convention is "Fix buy button disappearance on Mondays".

# <a name="PullRequests"></a>Pull Requests

<p align="justify">This is related to branching. After you've done developing/bug fixing on your own branch, it's time to merge your new code to Master. Rather than merging locally and individually, you should create a pull request on Github in the repo.</p>

<p align="justify">As for the pull request message, you should write the number of the issue your code is related to (e.g. "Fix #12" or "Implement #9"), and what features are implemented/bugs are fixed. This is very similar to writing a commit message.</p>

<p align="justify">It is also suggested that you select the "Squash" option when creating/approving a pull request. By selecting this option, all commits in the source branch will be combined into a single commit in the destination branch, making the history of the target branch (usually Master) clearer.</p>

# <a name="Issues"></a>Issues

<p align="justify">When a bug is found, if can be fixed by yourself, you can remember it and don't create an issue. If it needs to be fixed by others or you're not sure who should ask, create an issue in that repo, and attach appropriate labels.</p>

<p align="justify">One of the reasons we need to mention issue number in pull requests is that when a pull request is merged, the issue mentioned can be automatically closed.</p>

# <a name="Tests"></a>Tests

We use pytest to test our backend. Furthermore, we use coverage to test the coverage of the code.