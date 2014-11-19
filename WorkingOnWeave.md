## Outline dev process

Everyone has their own fork, and we use pull requests to keep as clean a history as possible in the main (zettio) repository.

To set things up, add a remote for the main repo. I call mine 'upstream'.

```bash
$ git remote add upstream git@github.com:zettio/weave
$ git remote set-url --push upstream NO_PUSH
```

The second line above is to prevent accidental pushes -- you can always reinstate the regular URL, for special circumstances, or use the repo URL directly.

In practice this means:
 * work on feature branches in your own fork for all but the simplest most uncontroversial changes
 * before you start a feature branch, make sure the branch you're branching from (probably master) is up to date with the main repo; e.g.,

```bash
$ git checkout master
$ git fetch upstream master
$ git merge --ff-only upstream/master
$ git checkout -b issuenum_feature_branch
```

 * before you submit a PR, make sure it's likely to merge cleanly, ideally as a fast-forward, to the main repo. This may involve a rebase; e.g.,

```bash
$ git fetch upstream master
$ git rebase upstream/master
```

This invariant should hold:
 * you can always fast-forward your master to upstream/master

#### Co-operating on feature branches

If co-operating on a feature branch, try to minimise the possibility of 3-way merges by only pushing when you can fast-forward. In essence, this means a similar workflow to the above: fast-forward onto the remote, do work, fetch and rebase if necessary, push.

## Working on docs

You will need a local `gh-pages` branch (due to the way the script is written); run the following *once*:

```sh
git fetch upstream gh-pages
git checkout -b gh-pages --track upstream/gh-pages
```

Thereafter, use the scripts `./bin/merge-into-gh-pages` and `./bin/publish-gh-pages` after merging a pull request; don't do anything "manually" in the gh-pages branch.

The github pages site lives in the subdirectory `site/`, and you can update documentation there. It won't appear on the site, however, until changes have been merged into gh-pages and pushed to the main repo. Since these steps need to be done with quite specific options and arguments, there is a script for each: `./bin/merge-into-gh-pages` and `./bin/publish-gh-pages` respectively.

The merge into gh-pages should happen when a PR is merged, though it is only strictly necessary if files in site/ have changed. In principle this could be done automatically, but we're doing it manually for now.
