## Block direct IP access
`sudo nano /etc/apache2/sites-available/direct.conf`
Type the following lines:
```apacheconf
<VirtualHost *:80>
    ServerName xxx.xxx.xxx.xxx
    Redirect permanent 403 $HOST
</VirtualHost>
```
* Replace xxx.xxx.xxx.xxx with your IP
* Replace $HOST with another url (absolute "http://xxxx/yyy" or relative "/yyy")
