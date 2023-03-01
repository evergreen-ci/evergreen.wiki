# Github Integrations

Specific Github pull request behavior can trigger behavior in Evergreen.

## Github Pull Request Testing

Evergreen has an option to create patches for pull requests and this can be defined on the project page. 

If "Automated Testing" is enabled, Evergreen will automatically create a patch for each pull request opened in the repository as well as each subsequent push to each pull request.

If you'd like the option of creating patches but wouldn't like it to happen automatically, you can enable "Manual Testing".

You can read more about these options [here](https://github.com/evergreen-ci/evergreen/wiki/Project-and-Distro-Settings#github-pull-request-testing).

#### Retry a patch

```
evergreen retry
```
Sometimes Evergreen has trouble creating a PR patch, due to internal server errors or Github flakiness. Commenting `evergreen retry` will attempt to recreate this patch. 

Note that this is specific to Github PR checks; it won't retry a commit queue patch. For that, re-type `evergreen merge` (detailed below).

#### Create a patch for manual testing

```
evergreen patch
```
If your project is configured for manual testing, then Evergreen will only add Github checks to the PR when prompted, as opposed to for every commit. Commenting `evergreen patch` will trigger this.

#### Refresh Github checks

```
evergreen refresh
```
Sometimes Evergreen has trouble sending updated Github statuses, so the checks on the PR may not accurately reflect the state of patch on Evergreen. This is especially troublesome when the repository requires passing checks. To re-sync the Github checks with Evergreen, comment `evergreen refresh` on the PR.

## Commit Queue 

Evergreen's commit queue merges changes after the code has passed a set of tests. You can read more about this [here](https://github.com/evergreen-ci/evergreen/wiki/Commit-Queue#commit-queue).

#### Add a PR to the commit queue

```
evergreen merge
<any text here will be added as the commit message>
```

To add a PR to the commit queue, comment `evergreen merge`. Any text after the newline will be added as the commit message.




