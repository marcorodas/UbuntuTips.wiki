Web Distributed Authoring and Versioning (WebDAV) is an extension of the Hypertext Transfer Protocol (HTTP).
1. Enable WebDAV modules (**dav, dav_fs**) and config directory
```bash
sudo a2enmod dav
sudo a2enmod dav_fs

# Prepare the directory to share
sudo mkdir /var/www/webdav 
sudo chown -R www-data:www-data /var/www/ 
```

3. Digest Authentication
Generate the file `users.password` that stores the passwords for the users. The **ream** field acts as a namespace for the users. We will use webdav as our realm. 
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

4. Edit the site configuration file (000-default.conf or 000-default-le-ssl.conf)
```apacheconf
DavLockDB /var/www/DavLock # DAV Lock database. The file does not need to be created.
<VirtualHost ....>
...
        Alias /webdav /var/www/webdav # Maps requests from http://your.server/webdav to the /var/www/webdav
        <Directory /var/www/webdav>   # Enable WebDAV for the /var/www/webdav folder.
            DAV On
            AuthType Digest
            AuthName "webdav"
            AuthUserFile /etc/apache2/users.password
            Require valid-user
        </Directory>
</VirtualHost>
...
```
5. Enable digest module `sudo a2enmod auth_digest`
6. Edit config apache file/directory creation permission 
```properties
...
umask 002 # Create files with 660 and folders with 700
```
7. Set permission to apache user and other servers users (e.g. tomcat8) to manual created subdirs 
```bash
cd /var/www/webdav
sudo setfacl -Rdm user:www-data:rwx subdir1
sudo setfacl -Rdm user:tomcat8:rwx subdir1
sudo setfacl -Rdm user:www-data:rwx subdir2
sudo setfacl -Rdm user:tomcat8:rwx subdir2
```
8. Restart `sudo service apache2 restart`