This page describes how to work on a Bene project under the standard ThinkShout model: a site that will be hosted on Pantheon and using the Bene upstream.

## Bene Repositories
The following repositories exist and are used for Bene projects.

[Bene](https://github.com/thinkshout/bene) -- The heart of the Bene project, this is a Drupal 8 Profile containing custom code and the list of required modules for Bene.

[Bene Project](https://github.com/thinkshout/bene-project) -- This is a scaffold for creating new Bene sites. You start here to create your initial project repository, and then ignore this repository. Instructions for how to use it to start a new project are [in the wiki](https://github.com/thinkshout/bene-project/wiki/WIP:-Local-Dev-Build-Documentation
).

[Bene Media](https://github.com/thinkshout/bene_media) -- A custom module packaging a bunch of standard media behaviors and features. This exists as a separate module to allow it to be used on other ThinkShout projects.

[Bene Upstream](https://github.com/thinkshout/bene-upstream) -- This is the Pantheon upstream for the Bene distribution. Any changes to the Master branch on this repository immediately show up on all Pantheon-hosted sites using the Bene upstream. Part of creating a release for Bene is to update this upstream using that release. Instructions for this are [in the wiki](https://github.com/thinkshout/bene-upstream/wiki/Creating-a-Release), where you can also find instructions for creating and testing a release candidate.

## Bene Site Structure
Instructions for creating a new Bene site are in the bene-project