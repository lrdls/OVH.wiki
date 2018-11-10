**sudo crontab -e**

choose nano 

- ( every 5 min )

`*/5 * * * * /usr/bin/php /var/www/html/WEBETPUISSOUDAIN/devices/newsletter.php`

- ( every 2 h)

`0 */2 * * * /usr/bin/php /var/www/html/WEBETPUISSOUDAIN/devices/newsletter.php`

- ( every day at 1PM )

`0 1 * * * /usr/bin/php /var/www/html/WEBETPUISSOUDAIN/devices/newsletter.php`

save (Y) -> fichier temporaire c'est normal!!! -> puis

**sudo service cron restart**

[_https://doc.ubuntu-fr.org/cron_](https://doc.ubuntu-fr.org/cron)

[https://www.rosehosting.com/blog/ubuntu-crontab/](https://www.rosehosting.com/blog/ubuntu-crontab/)

[https://crontab.guru/every-day-at-1am](https://crontab.guru/every-day-at-1am)