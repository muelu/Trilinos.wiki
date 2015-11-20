## MueLu pull requests

Initial fork of trilinos/Trilinos into muelu/Trilinos
Locally, each developers has
````
$ git clone git@github.com:trilinos/Trilinos
$ cd Trilinos
$ git remote add muelu-dev git@github.com:muelu/Trilinos
````
1. Developer Joe wants some code reviewed:
Creates a branch “joe-cool-feature-1”, works on a cool feature, commits to that branch and pushes it to muelu/Trilinos
   * `$ git push muelu-dev <name_of_local_branch>:<name_of_remote_branch>`
2. Joe does pull request against `muelu/Trilinos`, and lets people know when the branch is ready to be reviewed
3. Other developers can comment on that PR
  1. If the PR is fine, and no changes are required, Joe runs the checkin script against `trilinos/Trilinos`
    * Use `--rebase` version to avoid merges
    * Use `--no-rebase` to be a merge
  2. If the PR requires further work, Joe creates a new branch "joe-cool-feature-2" and cleans up and/or refactors the commits:
    * The easiest way is to be on the branch "joe-cool-feature-1" and do `git co -b "joe-cool-feature-2"`

4. Continue with step 2.

## Workflow for dealing with Developer-submitted Issues

* Issue opened by MueLu developer
  * Open against muelu/Trilinos
  * After code review and pushing to `trilinos/Trilinos`, close `muelu/Trilinos` issue by referencing commit in `trilinos/Trilinos`.

## How to keep trilinos/Trilinos and muelu/Trilinos synchronized

Note: 
* origin -> trilinos/Trilinos, master tracks origin/master
* muelu-dev -> muelu/Trilinos, master-muelu tracks muelu-dev/master
* muelu-sync directory uses master-muelu branch

````
    $ cd /home/aprokop/code/Trilinos/muelu-sync
    $ git fetch --all
    $ git rebase origin/master
    $ git push muelu-dev master-muelu:master
````