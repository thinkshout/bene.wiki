This page describes how to work on a Bene project under the standard ThinkShout model: a site that will be hosted on Pantheon and using the Bene upstream.

## Bene Repositories
The following repositories exist and are used for Bene projects.

[Bene](https://github.com/thinkshout/bene) -- The heart of the Bene project, this is a Drupal 8 Profile containing custom code and the list of required modules for Bene.

[Bene Project](https://github.com/thinkshout/bene-project) -- This is a scaffold for creating new Bene sites. You start here to create your initial project repository, and then ignore this repository. Instructions for how to use it to start a new project are [in the wiki](https://github.com/thinkshout/bene-project/wiki/WIP:-Local-Dev-Build-Documentation
).

[Bene Media](https://github.com/thinkshout/bene_media) -- A custom module packaging a bunch of standard media behaviors and features. This exists as a separate module to allow it to be used on other ThinkShout projects.

[Bene Upstream](https://github.com/thinkshout/bene-upstream) -- This is the Pantheon upstream for the Bene distribution. Any changes to the Master branch on this repository immediately show up on all Pantheon-hosted sites using the Bene upstream. Part of creating a release for Bene is to update this upstream using that release. Instructions for this are [in the wiki](https://github.com/thinkshout/bene-upstream/wiki/Creating-a-Release), where you can also find instructions for creating and testing a release candidate.

## Bene Site Structure
When working on a Bene site, your repository is a clone of the site's Pantheon repository. As a result, the repo contains the entire Drupal root, which is different from most ThinkShout projects. Here are some important paths in that Repository to keep in mind:

* `/composer.json` -- A surprisingly short composer.json, compared to other projects. This is because the responsibility for requiring modules and libraries is primarily handed off to the Bene profile.
* `/.git` -- Your site's git repo.
* `/.git/config` -- Your git config. The Origin repo should be pointed to Github, never to Pantheon. Pantheon may be added as a secondary remote if you are doing deployments only. Note that if you clone the Pantheon repo, it is easy to forget you have done this and accidentally work with the wrong Origin! If this happens, you won't see your changes on Github. To fix, add the github repo as a remote and push your changes there (and fix your Origin!).
* `/web/themes/custom` -- The vast majority of work on most Bene projects happens here. It should contain a theme with a name matching your project: `coolclient_bene` for example.
* `/web/profiles/bene` -- Where the bene profile lives. For development purposes, this may contain its own `.git`, which points to the [bene repository](https://github.com/thinkshout/bene). This can become very confusing! We discuss this more in "committing to Bene" below. Suffice it to say: any changes you make within this directory must be committed to the bene project itself you want them to persist.
* `/web/profiles/bene/composer.json` -- This is where most of the site's module & library requirements are dictated. If you are adding a new module to your project, it likely needs to be added here: NOT in composer.json at the top level.
* `/web/modules/contrib/` -- You should see all the contributed modules required by Bene here.
* `/web/profiles/bene/modules/contrib` -- This directory should always be empty or non-existant. It will appear, and get populated, if you run composer commands from `/web/profiles/bene`, which you may wish to do to require a new module. If this directory appears, you should move any modules contained up to `/web/modules/contrib` and delete it.

## Committing to Bene
If your work requires making changes to anything in the Bene profile (anything inside `/web/profiles/bene`), which is not uncommon, you need to submit those changes to Bene itself.

### Establishing a Bene Repo & Branch
Check to see if you have a `.git` inside `/web/profiles/bene`. If you do not, you'll need one. Replace your `/web/profiles/bene` directory by cloning the Bene repo. 
```
cd /web/profiles/
mv bene ~/old-bene-directory
git clone git@github.com:thinkshout/bene.git
git status
```
If you see a bunch of changes from the git status, this means that your site is not using the latest commit of Bene. Check your composer.json to figure out which branch, tag, or commit of Bene you are using, then check out that tag or commit:
```
cd bene
git checkout XXXXX
```
You can confirm that you found the right commit by running git status from the parent project: you should no longer see a swath of changes inside `/web/profiles/bene`.
Now, if you are not on a branch specific to your project, create one:
```
cd /web/profiles/bene
git checkout -b coolproject
```
You now have a Bene branch to work from. Each Bene Project should have its own base branch to work from while it is in development. Additional branches for separate tasks and tickets should be branched off of it.

### Committing to your Bene Branch
You now have 2 .git repositories watching the files in `/web/profiles/bene`: the one at the top of your project (your Project repo) and the one inside the profile (the Bene repo). While it is tempting to commit these files from your Project repo, that is a bad idea. The commit history for these files needs to exist within Bene itself.

You should create additional branches as needed within the Bene repo and push these changes, and manage related pull requests, through Bene. To pull these changes down to other copies of your Project, see the next section.

Note that you cannot make this easier by editing the Project repo's .gitignore, because changes to these files in Bene WILL eventually need to be committed to the repository.

### Using your Bene Branch
Your Bene Branch work will not be available to other collaborators on your project until you configure your project to use it.

You need to tell your project to use your new bene branch. From the root of your project:
`composer require drupal/bene dev-coolproject`
This will switch the project to using your new branch of Bene, pulling the latest version from Github. To get future changes on that branch, you can either add the latest # to your composer requirement:
`composer require drupal/bene dev-coolproject#abc123latesthash456xyz`
Or you can run `composer update drupal/bene`.

### Merging your Bene changes
Let's say you are working on a feature for your Project ("coolproject") in a branch called `42_meaning_of_life`. This is branched off of your primary `develop` branch. This work required some updates to Bene, so you forked your `coolproject` Bene branch, and have a sub-branch called `coolproject_42`. Now, you want to review and merge your changes.

On your `42_meaning_of_life` branch, create a sub-branch called `42_meaning_of_life_CLEANUP`. Edit Composer.json and change the reference to `"drupal/bene": "dev-coolproject-42"` to be `"drupal/bene": "dev-coolproject"`. Commit and push. This branch will be used to correct the develop branch after your pull request is approved.

Create a pull request to pull your CLEANUP branch into your `42_meaning_of_life` branch. The comment can be "do not review".

Create a pull request for your bene work in the Bene github repo, to pull `coolproject_42` into `coolproject`. In the comments, be sure to include a link to your Project ticket.

Create a pull request on your Project repo to merge `42_meaning_of_life` into `develop`. In the description, be sure to include a link to the first pull request.

You now have 3 pull requests: a Bene pull request, a Cleanup pull request, and a Project pull request. They should be merged in that order once the Bene and Project pull requests are approved: Merge the Bene pull request. Then Merge the Cleanup pull request. Then, finally, merge the Project pull request.

Now, checkout the develop branch of your project and pull changes. Then run `composer update drupal/bene` and commit the changes that come in: they should align with the work you just merged. Commit these changes with a reference to ticket 42.