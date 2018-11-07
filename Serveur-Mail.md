**sudo apt-get install ssmtp**

**sudo apt-get install mailutils**

**sudo nano /etc/ssmtp/ssmtp.conf**

It needs to include this:

> root=le.reve.de.la.salamandre@gmail.com

> AuthUser=le.reve.de.la.salamandre@gmail.com

> AuthPass=*******

> mailhub=smtp.gmail.com:587

> hostname=vps541787.ovh.net

> FromLineOverride=YES

> UseSTARTTLS=YES

echo "Hello world email body" | mail -s "Test Subject" destinataire@domain.com

**Install mpack**
sudo apt-get install mpack

**To send a file**
mpack -s "Test" /home/pi/some_folder/somefile.ext destinataire@domain.com

----

* http://www.raspberry-projects.com/pi/software_utilities/email/ssmtp-to-send-emails
* https://forum.ubuntu-fr.org/viewtopic.php?id=2022530
* https://doc.ubuntu-fr.org/ssmtp
* https://forum.ubuntu-fr.org/viewtopic.php?id=1490201
* https://gist.github.com/adamstac/7462202

**Max Limit (check php ini, max execution time 30 -> **

ini_set('max_execution_time', 300); //300 seconds = 5 minutes // top of php script

**Max Limit (n mail per hours etc) -> **

* https://support.google.com/a/answer/1366776
