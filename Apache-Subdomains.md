## Block direct IP access
* Type the following lines:
`sudo nano /etc/apache2/sites-available/direct.conf`
```apacheconf
<VirtualHost *:80>
    ServerName xxx.xxx.xxx.xxx
    Redirect permanent / $HOST
</VirtualHost>
```
* Replace xxx.xxx.xxx.xxx with your IP
* Replace $HOST with another url (absolute "http://xxxx/yyy/" or relative "/yyy/")
* Check config is OK `sudo apachectl configtest`
* `sudo a2ensite direct`
* Check site is enabled `sudo apachectl -S`
* `sudo service apache2 restart`

## New Subdomain
* Type the following lines:
`sudo nano /etc/apache2/sites-available/SUBDOMAIN.conf`
```apacheconf
...
<VirtualHost ...>
    ...
    ServerName subdomainname.domainname.com
    ...
</VirtualHost>
```
* Check config is OK `sudo apachectl configtest`
* `sudo a2ensite SUBDOMAIN`
* Check site is enabled `sudo apachectl -S`
* `sudo service apache2 restart`