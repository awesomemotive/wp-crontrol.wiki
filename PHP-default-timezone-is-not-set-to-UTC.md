If you're seeing the **PHP default timezone is not set to UTC** error message in WP Crontrol it means the default timezone for PHP on your server has been changed from UTC to something else (commonly the same timezone as on the General Settings screen). This is a configuration problem and will cause timezone related problems on your site that can be hard to identify and hard to diagnose.

WP Crontrol highlights this problem because it can cause issues that relate to cron events, for example missed cron events, scheduled posts being published at the wrong time, or an incorrect time being set for events that you manage through WP Crontrol, WP-CLI, or any other cron event management tool. WordPress itself highlights this problem on the Site Health screen that can be found under the Tools menu, although this screen doesn't currently provide much information.

This value should not be changed from UTC even when your site is operating with a different timezone on the General Settings screen. Doing so can cause bugs where the UTC offset gets doubled up in time calculations.

## What's the cause?

Almost certainly the cause is some code on your site in a plugin, a theme, or in `wp-config.php` which is calling the `date_default_timezone_set()` function with a timezone value other than UTC.

In order to fix this problem you'll need to identify where the call to `date_default_timezone_set` is and remove it, after determining what other functionality on your site might be relying on its value. How you do that depends entirely on your site and is outside the scope of this help page.

## Further reading

* https://wpvip.com/documentation/vip-go/use-current_time-not-date_default_timezone_set/
* https://make.wordpress.org/core/2019/09/23/date-time-improvements-wp-5-3/