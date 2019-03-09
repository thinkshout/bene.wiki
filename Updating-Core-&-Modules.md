* Create a branch for your work: '205_updates'
* run composer require on each item you would like to update. Be sure to enforce the level of update you require. For Drupal Core, be particularly specific: `composer require drupal/core 8.6.10`
* Review the patches for items you are updating. Did they fail to apply? Are they no longer needed? Is there an updated patch? Updates composer.json as appropriate.
* Commit your changes to composer.json. Note that composer.lock is ignored, and this is normal. That is why you must be forceful in your requirements: you can't just run `composer update` -- that doesn't do anything away from your local environment!
* Push your branch and create a pull request.
