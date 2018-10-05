### When performing dev work on the base bene distro:

 - Go to `~/Sites/`, and run `composer create-project thinkshout/bene-project:dev-pantheon SITENAME --stability dev --no-interaction`
 - `cd SITENAME`, `composer install`.
 - `robo configure` then `robo configure --db-name=bene`, then `robo install`.
 - `cd ~/Sites/SITENAME/web/profiles/bene`.
 - `drush mi --all`

### Configure for local development:
 - Enable Twig debugging in `sites/default/services.yml` by setting debug: true.
 - From `/web/`, run `chmod 777 sites/default` then:
 - `cp sites/example.settings.local.php sites/default/settings.local.php`
 - Uncomment the `settings.local.php` lines in `settings.php`.
 - `drush cr` and you should be ready to work. 


### To pull in updates to the profile: 
 - Run `robo dev:update` from the project root (`~/Sites/SITENAME`).

### Theming
 - Note that the `bene_base` theme, used on the first 3 bene sites, is now deprecated. Work there should only be done if in support of those sites, and it is preferable to update their themes to be based on the new `bene_parent` theme.
 - `cd` to the `bene_parent` theme if you are doing core distro development:
    `cd ~/Sites/SITENAME/web/profiles/bene/themes/bene_parent;`

 - `cd` to the bene_child theme if you are working on theming of a distro:
    `cd ~/Sites/SITENAME/web/profiles/bene/themes/bene_child;`

 - `rake install`
 - `rake serve`
