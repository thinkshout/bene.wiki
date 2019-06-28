## Configuration
- [ ] Check what Bene branch the site is linked to, it should be the latest tagged release.
- [ ] Create a custom 404 page (basic page), and set it at /admin/config/system/site-information
- [ ] Set the Google Analytics ID at /admin/config/system/google-analytics (or using GTM).
- [ ] Set site name at /admin/config/system/site-information
- [ ] Set contact us email (/admin/structure/contact/manage/contact_us)
- [ ] Set email address at /admin/config/system/site-information
- [ ] Add SPF record https://pantheon.io/docs/email/#are-there-spf-records-for-pantheons-local-mta-postfix
- [ ] Pantheon: Make sure backups are running (daily and weekly)
- [ ] Check /admin/config/development/logging (should have None and 1000)
- [ ] Check /admin/config/development/performance (should have 15 minutes or 1 hour and both boxes checked)
- [ ] Enable Redis on Pantheon (settings)
- [ ] Ensure all dev modules are disabled (todo: devel, stage_file_proxy, kint, reroute_email, etc.)
- [ ] Do a Google Lighthouse test (browser dev tools)
- [ ] Review Drupal error logs
- [ ] Review PHP errors (todo: Pantheon dashboard fine?)
- [ ] Review browser console errors
- [ ] Check for security updates to core/modules.

## Launch prep
- [ ] Make sure Pantheon account is paid
- [ ] Set TTL in DNS to 15 minutes
- [ ] On Pantheon, live tab, under Domains/HTTPS connect domains (example.org and www.example.org).
- [ ] If possible, download HTTPS validation files and have person who manages DNS put those in the right spot.

## Launch
- [ ] Set domain in settings.php (https://pantheon.io/docs/redirects/#redirect-to-https-and-the-primary-domain), push up to test.
- [ ] Ensure there's a redirect from live-myproject.pantheonsite.io to the live domain in settings.php.
- [ ] Change DNS.
- [ ] As soon as Pantheon says domains are launched, Push domain change in settings.php to live.
- [ ] Set TTL in DNS to one day (no rush).


## Content

## Redirects

