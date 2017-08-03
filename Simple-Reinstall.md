### When performing dev work on the base bene distro:

 - Go to `~/Sites/`, and run `composer create-project thinkshout/bene-project:dev-pantheon SITENAME --stability dev --no-interaction`
 - `cd SITENAME`, `composer install`.
 - `robo configure` then `robo configure --db-name=bene`, then `robo install`.
 - `cd ~/Sites/SITENAME/web/profiles/bene`.
 - `drush mi --all`

### To pull in updates to the profile: 
 - run `robo dev:update` from the project root (`~/Sites/SITENAME`).