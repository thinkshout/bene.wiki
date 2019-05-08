* Clone the bene repo: `git clone git@github.com:thinkshout/bene.git`.
* Make sure you are on the 8.x-2.x branch.
* Add Drupal as a remote `git remote add drupal git@git.drupal.org:project/bene.git`.
* Update core: `composer require drupal/core:^8.6.15`. (replace 8.6.15 with latest version)
* Update modules: Look on an existing site or build one locally, enable all bene modules that are listed in composer.json (under require) and get the security notices from /admin/reports/updates.
* Try re-applying patches using
  * `rm -rf ./vendor/`
  * `rm composer.lock`
  * `composer install`.
  * If one fails, perhaps patch is no longer needed or check for an updated patch. Update composer.json as appropriate. 
* Commit your changes to composer.json. Note that composer.lock is ignored, and this is normal. That is why you must be forceful in your requirements: you can't just run `composer update` -- that doesn't do anything away from your local environment!
* `git push -u origin 8.x-2.x`
* `git push -u drupal 8.x-2.x`
* Determine what the new tags should be using git tag (one for Packagist (Semver), one for drupal.org)
  * If the latest Drupal tag was `8.2.7`, then do `git tag 8.2.8`
  * If the latest Packagist tag was `8.x-2.07`, then do `git tag 8.x-2.08`
* `git push -u origin --tags`
* `git push -u drupal --tags`

Note: consider updating this process to include branch from 8.x-2.x/PR to 8.x-2.x for all changes before we set new tags.