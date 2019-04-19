We're using the [https://github.com/thinkshout/bene-upstream/wiki](bene-upstream) site as the example here.
* Clone your repo.
* `composer update thinkshout/bene --with-dependencies` (if the release is brand new, you might need `composer clear-cache`).
* composer.lock should be the only change that shows.
* Commit and push your changes.

Notes specific to the bene-upstream site:
* `git clone git@github.com:thinkshout/bene-upstream.git`
* Remove all but the top level git directory (use `find . -name .git`)
* You'll see a lot of changed files on bene-upstream which is fine.