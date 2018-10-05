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
```
