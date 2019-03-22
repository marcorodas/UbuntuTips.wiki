Web Distributed Authoring and Versioning (WebDAV) is an extension of the Hypertext Transfer Protocol (HTTP).
1. Enable WebDAV modules (**dav, dav_fs**) `sudo a2enmod dav && sudo a2enmod dav_fs`
2. Config shared directory
```bash
# Create root directory to share
sudo mkdir /var/www/webdav 
# Set permission to apache user 
sudo chown -R www-data:www-data /var/www/webdav

# Prepare subdirectories to share
sudo mkdir /var/www/webdav/subdir1 
sudo mkdir /var/www/webdav/subdir2 
# Set permission to apache user 
sudo setfacl -Rdm user:www-data:rwx /var/www/webdav/subdir1
sudo setfacl -Rdm user:www-data:rwx /var/www/webdav/subdir2
# Set permission to another server user (e.g. tomcat8)
sudo setfacl -Rdm user:tomcat8:rwx /var/www/webdav/subdir1
sudo setfacl -Rdm user:tomcat8:rwx /var/www/webdav/subdir2
# To see folder permission recursively use: 
# sudo getfacl -R /var/www/webdav/subdir2
```

3. Digest Authentication
Generate the file `users.password` that stores the passwords for the users. The **ream** field acts as a namespace for the users. We will use _webdav_ as our realm. 
```bash
# Dependencies needed to generate the digest file
sudo apt-get install apache2-utils 

# User creation 
sudo htdigest -c /etc/apache2/users.password webdav user1 
# -c: create users.password file, use only once.
sudo htdigest /etc/apache2/users.password webdav user2

# Allow Apache to read the password file
sudo chown www-data:www-data /etc/apache2/users.password  
```

4. Edit the site configuration file  
`sudo nano /etc/apache2/sites-enabled/000-default.conf` or  
`sudo nano /etc/apache2/sites-enabled/000-default-le-ssl.conf` (for TLS: Transport Layer Security)
```apacheconf
DavLockDB /var/www/DavLock # DAV Lock database. The file does not need to be created.
<VirtualHost ....>
...
        Alias /webdav_folder /var/www/webdav # Maps requests from http://your.server/webdav_folder to the /var/www/webdav
        <Directory /var/www/webdav>   # Enable WebDAV for the /var/www/webdav folder.
            DAV On
            AuthType Digest
            AuthName "webdav"
            AuthUserFile /etc/apache2/users.password
            Require valid-user
        </Directory>
        <Location "/webdav_folder">
            Require user user1 user2
        </Location>
</VirtualHost>
...
```
5. Enable digest module `sudo a2enmod auth_digest`
6. Edit config apache file/directory creation permission
`sudo nano /etc/apache2/envvars`
```properties
...
umask 002 # Create files with 660 and folders with 700
```
7. Restart `sudo service apache2 restart`