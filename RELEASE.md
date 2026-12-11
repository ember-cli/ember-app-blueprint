# Release Process

This blueprint follows the same channel-based release process as [`ember-cli`](https://github.com/ember-cli/ember-cli/):

* `release` - This branch represents the `latest` dist-tag on NPM
* `beta` - This branch represents the `beta` dist-tag on NPM
* `main` - The branch represents the `alpha` dist-tag on NPM

Most changes to this repo should be made as a PR that targets the `main` branch and then makes their way through `beta` and `release` over the course of 12 weeks as part of the Ember release train. Generally speaking we do not backport functional changes to `beta` or `release` but we can if needs be.

This release process is managed by [release-plan](https://github.com/embroider-build/release-plan) which means that all changes should be made as a pull request to make sure it is captured in the changelog.

## Release process overview

During the release week each of the versions are effectively "promoted" i.e. the current `beta` version is released as `latest`, the current `alpha` version is released as `beta` and a **new** `alpha` version is created. This requires PRs to each of the active branches to update the `ember-source` version. Each of those PRs that update dependencies should be marked as `enhancement` if we are releasing a minor version.

The release process during release week should look like this:

- Wait for `ember-source` to be released first
- Merge any outstanding `Prepare Alpha Release` branches
- Do an intial stable release from the `release` branch
- do the initial stable release on the `ember-cli/ember-cli` repo
- update the ember-cli dependency on this repo and continue the release process here
- Merge `release` into `beta`
- Do a `beta` release
- Merge `beta` into `main`
- Do an `alpha` release

### Merge any outstanding `Prepare Alpha Release` branches

This makes sure that you are starting from a "clean slate" before doing any other releases. This will make each of the following steps easier to follow.

You can use [this saved search](https://github.com/ember-cli/ember-app-blueprint/pulls?q=is%3Apr+is%3Aopen+Prepare) to find any outstanding `Prepare Release` branches.


### Initial Stable Release from the `release` branch

- run `scripts/promote-beta-to-stable.sh <major.minor>` e.g. `scripts/promote-beta-to-stable.sh 6.4`
  - if the script stops on merge conflicts, resolve them, `git add` the files, and run the script again

<details><summary>How to do what the script does manually</summary>

- fetch latest from origin `git fetch`
- create a new branch to do the release e.g. `git checkout --no-track -b release-plan-6-4 origin/release`
  - note: branches named like `release-6-4` are used to manage LTS patch releases so we don't want to create a branch with that name at this time
- Merge `origin/beta` into the release branch
  - `git merge origin/beta --no-ff`
  - **make sure to not update the .release-plan file** this should only ever be changed by the release-plan github scripts
  - **make sure to not update the .github/workflows/plan-stable-release.yml file** this should still plan a stable release
  - **make sure to not update the .github/workflows/publish.yml file** this should still publish a stable release
  - **make sure to not update the CHANGELOG.md file** so as not to include the beta or alpha changelogs in the next release
  - make sure to not update the version in the package.json during this step, this will be release-plan's job
  - make sure to not add the `release-plan` config section to the package.json during this step. We are releasing a real release so we don't want to configure release-plan to do a pre-release.
  - commit this merge
- Update blueprint dependencies to latest

  ```
  pnpm dlx update-blueprint-deps --filter 'ember-source' --tag latest package.json files/package.json
  pnpm dlx update-blueprint-deps --filter '.*' package.json files/package.json
  ```

- run `pnpm install` to make sure the lock file is up to date
- commit this update `git commit -am "update blueprint dependencies to latest"`
- push and open a PR targeting `release` with a PR title like `Promote Beta and update all dependencies for 6.4 release`
- mark this PR as an `enhancement` if it is a minor release, or `breaking` if it is a major release

</details>

- check that everything is ok (i.e. that CI has run correctly and that you have the changes you expect)
- merge branch
- check that the `Prepare Release` PR has been correctly opened by `release-plan`
- review the included PRs in the changelog and add `ignore` to things that shouldn't be there
- after adding any `ignore` labels, wait for the `Prepare Release` PR to be updated
- Merge the `Prepare Release` branch when you are ready to release
- Check the `Publish` GitHub action to make sure the release succeeded

### Release ember-cli and update that dependency

- Go to the [ember-cli release process](https://github.com/ember-cli/ember-cli/blob/master/RELEASE.md) and complete the initial stable release
- Make sure that the ember-cli release process is completed and the new stabel release is on npm before continuing here
- run `scripts/update-ember-cli.sh`
  - the script reads the version from `ember-cli@latest` on npm, and makes a branch like `update-ember-cli-6-4`

<details><summary>How to do what the script does manually</summary>

- fetch latest from origin `git fetch`
- create a new branch to update the ember-cli dependency e.g. `git checkout --no-track -b update-ember-cli-6-4 origin/release`
- Update ember-cli

  ```
  pnpm dlx update-blueprint-deps --filter ember-cli --tag latest package.json files/package.json
  ```
- run `pnpm install` to make sure that the pnpm-lock is updated
- commit this update `git commit -am "update ember-cli dependency to latest"`
- push and open a PR targeting `release` with a PR title like `Update ember-cli to 6.4`
- mark this PR as a `bug` to make sure it goes out in a patch release

</details>

- check that everything is ok (i.e. that CI has run correctly and that you have the changes you expect)
- merge the PR
- check that the `Prepare Release` PR has been correctly opened by `release-plan`
  - note: if there are a lot of unrelated PRs (e.g. for previous releases) that you don't want in the release notes you can add the `ignore` label to them
- Merge the `Prepare Release` branch when you are ready to release
- Check the `Publish` GitHub action to make sure the release succeeded


### Beta release from the `beta` branch

- run `scripts/promote-alpha-to-beta.sh`
  - the script reads the alpha version from `origin/main`, and makes a branch like `merge-release-6-5`
  - if the script stops on merge conflicts, resolve them, `git add` the files, and run the script again

<details><summary>How to do what the script does manually</summary>

- fetch latest from origin `git fetch`
- create a new branch to merge `release` into `beta` e.g. `git checkout --no-track -b merge-release-6-5 origin/beta`
- merge release into this new branch e.g. `git merge origin/release --no-ff`
  - **make sure to not update the .release-plan file** this should only ever be changed by the release-plan github scripts
  - **make sure to not update any .github/workflows/plan-beta-release.yml file** this should still plan a beta release
  - **make sure to not update any .github/workflows/publish.yml file** this should still publish a beta release
  - make sure to not update the version in the package.json during this step, that step comes later
  - make sure to not remove the `release-plan` config section of the the `package.json` during this step.
  - commit this merge
- merge master into this new branch too e.g. `git merge origin/main --no-ff`
  - **make sure to not update the .release-plan file** this should only ever be changed by the release-plan github scripts
  - **make sure to not update the CHANGELOG.md file** in this step. It should match the changelog on `origin/release` at this stage.
  - update the alpha version in package.json to be a beta i.e. if the incoming merge is `"version": "6.6.0-alpha.3",` update it to `"version": "6.6.0-beta.0",`
  - make sure not to update the `release-plan` config in `package.json`
  - if `package.json` or `files/package.json` has conflicts in dependency ranges, take the `origin/main` side. The next step updates those ranges again.
  - if `pnpm-lock.yaml` has conflicts, take the `origin/main` copy. `pnpm install` rebuilds it in a later step.
  - commit this merge
- Update blueprint dependencies to beta

  ```
  pnpm dlx update-blueprint-deps --filter ember-source --tag beta package.json files/package.json
  pnpm dlx update-blueprint-deps --filter '.*' package.json files/package.json
  ```

- run `pnpm install` to install any updated packages
- commit this update `git commit -am "update blueprint dependencies to beta"`
- push and open a PR targeting `beta` with a PR title like `Prepare 6.5-beta`
- mark this PR as an `enhancement`

</details>

- check that everything is ok i.e. CI passes
- merge the `merge-release` branch into `beta` in GitHub
- check that the `Prepare Beta Release` PR has been correctly opened by `release-plan`
  - note: the release-plan config will automatically make this version a pre-release
  - note: if there are a lot of PRs for previous releases that you don't want in the release notes you can add the `ignore` label to them
- Merge the `Prepare Beta Release` when you are ready to release the next beta version
- Check the `Publish` GitHub action to make sure the release succeeded


### Alpha release from the `main` branch

- run `scripts/next-alpha.sh`
  - the script reads the beta version from `origin/beta`, and makes a branch like `merge-beta-6-7`
  - if the script stops on merge conflicts, resolve them, `git add` the files, and run the script again

<details><summary>How to do what the script does manually</summary>

- fetch latest from origin `git fetch`
- create a new branch to merge `beta` into `main` e.g. `git checkout --no-track -b merge-beta-6-7 origin/main`
- merge beta into this new branch e.g. `git merge origin/beta --no-ff`
  - **make sure to not update the .release-plan file** this should only ever be changed by the release-plan github scripts
  - make sure to not update the `release-plan` config section to the `package.json` during this step.
  - **make sure to not update any .github/workflows/plan-alpha-release.yml file** this should still plan an alpha release
  - **make sure to not update any .github/workflows/publish.yml file** this should still publish an alpha release
  - make sure to not update the version in the package.json during this step, that step comes next
  - if `package.json` or `files/package.json` has conflicts in dependency ranges, take the `origin/beta` side. A later step updates those ranges again.
  - if `pnpm-lock.yaml` has conflicts, take the `origin/beta` copy. `pnpm install` rebuilds it in a later step.
  - commit this merge
- manually update the version in package.json to be the next alpha.
  - e.g. if the current alpha is `"version": "6.6.0-alpha.3",` update it to be `"version": "6.7.0-alpha.0",`
- commit this change to the version in package.json: `git commit -am "update to the next alpha version"`
- Update blueprint dependencies to alpha

  ```
  pnpm dlx update-blueprint-deps --filter ember-source --tag alpha package.json files/package.json
  pnpm dlx update-blueprint-deps --filter '.*' package.json files/package.json
  ```

- run `pnpm install` to make sure the lock file is up to date
- commit this update `git commit -am "update blueprint dependencies to alpha"`
- push and open a PR targeting `main` with a PR title like `Prepare 6.7-alpha`
- mark this PR as an `enhancement`

</details>

- check that everything is ok i.e. CI passes
- merge the `merge-beta` branch into `main` in GitHub
- check that the `Prepare Alpha Release` PR has been correctly opened by `release-plan`
  - note: the release-plan config will automatically make this version a pre-release
  - note: if there are a lot of PRs for previous releases that you don't want in the release notes you can add the `ignore` label to them
- Merge the `Prepare Alpha Release` when you are ready to release the next alpha version
- Check the `Publish` GitHub action to make sure the release succeeded

### Update all packages

In the `update-blueprint-deps` steps described above we updated all packages that had in-range updates available. We also need to apply any out-of-range updates as part of the release process.

Once the Alpha release has been completed we should run the following command to see if there are any releases that have out-of-range updates available:

```
pnpm dlx update-blueprint-deps --filter '.*' --tag latest package.json files/package.json
```

This is not intended to be committed and opened as a single PR, it is for illustrative purposes only. If your git diff shows that there are any packages that need to have the range updated (i.e. we have a `^` dependency defined but there is a new major release available) then you should run the same command to update that package with a filter on the package name e.g.

```
pnpm dlx update-blueprint-deps --filter 'walk-sync' --tag latest package.json files/package.json
```


### Release ember-cli and update ember-cli versions

After doing all this release process you can go and release ember-cli. Once ember-cli has been updated you will need to come back here and update the ember-cli reference to be the release (and not the pre-release) for each of the branches.

This is necessary because we're not in the same repository and can't make release `ember-cli` and `@ember/app-blueprint` atomically.


## Changelog updates

`release-plan` is designed to automatically generate a Changelog that includes the titles of every PR that was merged since the last release. As we would like to make use of this auto-generated Changelog we need to make sure that PRs are named correctly and the Changelog included in the "Prepare Release" PRs are what we were expecting.

If you want to change the content of the Changelog then you should update the PR titles you want to update and re-run the `Prepare Release` CI job for that branch. If there are PRs that you would prefer to exclude from the changelog (such as the `merge-beta` or `merge-release` PRs) then you can add the `ignore` label to the PR and they will be removed from the changelog.

## Patch Releases

Now that we're using release-plan for all releases, patch releases have become super easy! Every time you merge a PR to any branch that is being released with `release-plan` a new `Prepare Release` PR will be created. When you merge this `Prepare Release` branch it will automatically release the new Patch version.

> [!NOTE]
> If you merge a patch into any branch other than main, you **must** merge all branches forward i.e. release -> beta -> main so that the change gets applied to all branches correctly. For example: if you update a dependency on the `release` branch, you should then create a branch from `beta` and merge `release` into that branch and open a PR with this change to target `beta`. The same should happen from `beta` to `main`. 
