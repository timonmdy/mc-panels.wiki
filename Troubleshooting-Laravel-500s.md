# Laravel 500s: root-owned daily logs

## What happens

Pterodactyl's PHP-FPM runs as `www-data`, but root's cron runs `artisan schedule:run` as `root`. Laravel's `daily` logger creates `storage/logs/laravel-YYYY-MM-DD.log` using the scheduler's user. That day's file can therefore be `root:root` and mode `0644`; PHP-FPM cannot append to it, and panel API requests start returning 500s.

This was confirmed by a root-owned daily log and this root crontab entry:

```cron
* * * * * php /var/www/pterodactyl/artisan schedule:run >> /dev/null 2>&1
```

## One-time fix

Edit root's crontab:

```bash
sudo crontab -u root -e
```

Replace the scheduler line with:

```cron
* * * * * runuser -u www-data -- /usr/bin/php /var/www/pterodactyl/artisan schedule:run >> /dev/null 2>&1
```

If today's log is already root-owned, fix just that file once:

```bash
sudo chown www-data:www-data /var/www/pterodactyl/storage/logs/laravel-$(date +%F).log
```

Adjust the PHP binary and panel path if yours differ. Do not use `chmod 777` or recursively change all panel permissions.

## Why this belongs on the host

The cron user is chosen by the host, not by an extension. Running the scheduler as `www-data` makes Laravel's scheduled tasks create logs writable by PHP-FPM. MC Panels sends its own scheduled debug output to stderr, but cannot change the user used by Pterodactyl's global scheduler.

For related access-control practices, see [Security](Security).
