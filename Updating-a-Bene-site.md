* Clone your site repo.
* `composer update thinkshout/bene --with-dependencies` (if the release is brand new, you might need `composer clear-cache`).
* Confirm latest core version and patches apply without errors.
* composer.lock should be the only change that shows, unless scaffolded files (anything in `web/*`, `default.settings.php`, etc.) changed.
* Commit and push your changes.
* Create a Pull Request from develop to master. Review if needed, make sure tests pass, merge.
* On Pantheon, make a backup of test (Manually or using `terminus backup:create wri-bene.test`) push code up to test, copy the live database/files to test, clear cache.
* Do a `drush updb` and `drush cr`.
* Check out the site to make sure it works right. Update the GitHub ticket and assign to the client for QA.

Notes specific to the bene-upstream site:
* `git clone git@github.com:thinkshout/bene-upstream.git`
* Remove all but the top level git directory (use `find . -name .git`)
* You'll see a lot of changed files on bene-upstream which is fine.