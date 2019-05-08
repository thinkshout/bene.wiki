We need to create a new release in two places:

## Packagist (automatically synched with GitHub)
* Go to https://github.com/thinkshout/bene/tags
* Find the tag you just pushed (Packagist/semver style: 8.2.8 for example), click the three dots on the right and 'Create release'.
* Add a title (just use the tag so '8.2.8' for example)
* Add a description using `drush rn` (https://www.drupal.org/project/grn), remove merge commits.
* confirm new release shows up on https://packagist.org/packages/thinkshout/bene

## drupal.org
* [Go here](https://www.drupal.org/node/add/project-release/2885794)
* Select the tag you just pushed.
* Paste release notes from Packagist.
* **Never choose Release type: Security Update.**
* Can take a couple minutes to process.
* Confirm new release shows up on https://www.drupal.org/project/bene




