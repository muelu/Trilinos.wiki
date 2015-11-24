## MueLu pull requests

These are instructions on how to submit pull requests for changes to MueLu.
Initial fork of trilinos/Trilinos into muelu/Trilinos

### Step 1
Locally, you should:
````
$ git clone git@github.com:trilinos/Trilinos
$ cd Trilinos
$ git remote add muelu-dev git@github.com:muelu/Trilinos
````

### Step 2

1. When you are developing a feature that you would like to be reviewed:
   * Create a branch:
     * `$ git checkout -b "joe-cool-feature-1"`
   * Commit the code for the feature to that branch.
   * Push the branch to muelu/Trilinos:
     * `$ git push muelu-dev joe-cool-feature-1:<name_of_remote_branch>`
2. On https://github.com/muelu/Trilinos, navigate to the branch you just created.  Click the green "New pull request" button to create a pull request against `muelu/Trilinos`.  This lets other developers know that the branch is ready to be reviewed.
3. Other developers can comment on that pull request.
  1. If it is fine, and no changes are required, run the checkin script against `trilinos/Trilinos`
    * Use `--rebase` version to avoid merges
    * Use `--no-rebase` to be a merge
  2. If the request requires further work, create a new branch "joe-cool-feature-2" and cleans up and/or refactor the commits:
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