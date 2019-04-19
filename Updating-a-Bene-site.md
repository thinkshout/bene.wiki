We're using the [https://github.com/thinkshout/bene-upstream/wiki](bene-upstream) site as the example here.
* `git clone git@github.com:thinkshout/bene-upstream.git` (replace this with your target site).
* `composer update thinkshout/bene --with-dependencies` (if the release is brand new, you might need `composer clear-cache`).
* composer.lock should be the only change that shows (on bene-upstream you'll see a lot more which is fine).