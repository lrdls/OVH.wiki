**sudo crontab -e**

choose nano 

- ( tous les 5 min )

`*/5 * * * * /usr/bin/php /var/www/html/WEBETPUISSOUDAIN/devices/newsletter.php`

- ( tous les mois )

`xxxxxxx /usr/bin/php /var/www/html/WEBETPUISSOUDAIN/devices/newsletter.php`

save (Y) -> faux fichier temporaire c'est normal

[_https://doc.ubuntu-fr.org/cron_](https://doc.ubuntu-fr.org/cron)