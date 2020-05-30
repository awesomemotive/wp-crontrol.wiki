If you're seeing the **PHP default timezone is not set to UTC** error message in WP Crontrol it means the timezone that PHP uses on your server has been changed from UTC to something else. This is a misconfiguration.

## Why is this a problem?

The default timezone used by PHP should not be changed even when your site is using a non-UTC timezone on the General Settings screen. Doing so can cause bugs where timezone offset calculations get unexpectedly doubled or not accounted for.

WP Crontrol highlights this problem because it can cause:

* Cron events to be missed or incorrectly scheduled
* Scheduled posts to be published at the wrong time
* Events that you edit to use the wrong timezone

This is _not_ a problem specific to WP Crontrol. It will affect any tool which manages cron events in WordPress.

This is also not a problem specific to cron events. WordPress itself highlights the problem on the Site Health screen under the Tools menu, although this screen doesn't currently provide much information.

## What's the cause?

Almost certainly the cause is some code on your site in a plugin, a theme, or in `wp-config.php` which is calling the `date_default_timezone_set` function with a timezone value other than UTC.

## How do I fix it?

In order to fix this problem you'll need to identify where the call to `date_default_timezone_set` is and remove it, after determining what other functionality on your site might be relying on its value. How you do that depends entirely on your site and is outside the scope of this help page.

## Further reading

* https://wpvip.com/documentation/vip-go/use-current_time-not-date_default_timezone_set/
* https://make.wordpress.org/core/2019/09/23/date-time-improvements-wp-5-3/