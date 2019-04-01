## Apache + Tomcat8 + HTTPS
* Install `sudo apt install apache2 openjdk-8-jre tomcat8`
* [Mod_jk: Apache Tomcat Connector](https://github.com/marcorodas/UbuntuTips/wiki/Apache---Tomcat-8---HTTPS-Configuration#mod_jk-apache-tomcat-connector)
* [UFW: Uncomplicated Firewall](https://github.com/marcorodas/UbuntuTips/wiki/Home#ubuntu)

## Apache
* [File Structure](https://github.com/marcorodas/UbuntuTips/wiki/Apache-Tomcat-Files-Location#apache)
* [HTTPS: Certbot For Apache](https://github.com/marcorodas/UbuntuTips/wiki/Apache---Tomcat-8---HTTPS-Configuration#certbot-for-apache)
* [WebDAV](https://github.com/marcorodas/UbuntuTips/wiki/Apache-WevDAV)
* [Custom Error Pages](https://www.digitalocean.com/community/tutorials/how-to-configure-apache-to-use-custom-error-pages-on-ubuntu-14-04)
* Get enabled sites/subdomains `sudo apachectl -S`
* Redirect root directory to a subdirectory   `sudo nano /etc/apache2/sites-enabled/000-default-le-ssl.conf`
```xml
<VirtualHost ...>
    <Directory "/">
         RedirectMatch ^/$ /sample/
    </Directory>
</VirtualHost>
```

### Security
* Edit `/etc/apache2/conf-enabled/security.conf`. Set/Add `ServerSignature Off` `ServerTokens Prod`. Restart `service apache2 restart`
* [Fail2Ban](https://github.com/marcorodas/UbuntuTips/wiki#ubuntu)
* [mod_evasive](https://github.com/marcorodas/UbuntuTips/wiki/Apache-mod-evasive) `sudo apt install libapache2-mod-evasive`
* [Block Direct IP Access](https://github.com/marcorodas/UbuntuTips/wiki/Apache-Subdomains#block-direct-ip-access)
* [New Subdomain](https://github.com/marcorodas/UbuntuTips/wiki/Apache-Subdomains#new-subdomain)

## Tomcat
* [File Structure](https://github.com/marcorodas/UbuntuTips/wiki/Apache-Tomcat-Files-Location#tomcat-8)
* [Custom Error Pages](https://github.com/marcorodas/UbuntuTips/wiki/Tomcat-Error-Pages)
* JSP: Home `<a href="//${pageContext.request.serverName}">Home</a>`
* [JSP: Use declared variable in included page](https://github.com/marcorodas/UbuntuTips/wiki/JSP---Include---Variables)

## MySql
* Install `sudo apt install mysql-server`
* Root password and more security configurations `mysql_secure_installation`
* [Change Default Port (3360)](https://github.com/marcorodas/UbuntuTips/wiki/MySql-Configuration#change-default-port-3360)
* [Root Pass Reset](https://github.com/marcorodas/UbuntuTips/wiki/MySql-Configuration#reset-root-pass)
* [Root access from all hosts](https://github.com/marcorodas/UbuntuTips/wiki/MySql-Configuration#root-access-from-all-hosts)
* Full Backup `sudo mysqldump -u USER -pPASS -h host -Pport dbname -R > dbname_dump.sql`
* Restore `mysql -u USER -pPASS -h host -Pport dbname < dbname_dump.sql`
* List users `SELECT User, Host FROM mysql.user;`
* User creation `CREATE USER 'user_name'@'%' IDENTIFIED WITH mysql_native_password BY 'user_pass';`
* Grant user privileges `GRANT ALL PRIVILEGES ON db_name.* TO 'user_name'@'%' IDENTIFIED WITH mysql_native_password BY 'user_pass';`
* Allow MySQL connections through firewall `sudo ufw allow mysql` or `sudo ufw allow custom_port`
* [Move a MySQL Data Directory to a New Location](https://www.digitalocean.com/community/tutorials/how-to-move-a-mysql-data-directory-to-a-new-location-on-ubuntu-18-04)

## Nodejs
* Install `sudo apt install nodejs`

## Java
* JavaFx on top of other applications `stage.setAlwaysOnTop(true);`

## Ubuntu
* Version & codename `lsb_release -dc` lbs: linux standard base, -d: description, -c: codename
* Kernel & hardware `uname -a`
* Public IP `curl ipinfo.io`
* Create User `adduser newuser`
* Switch user `su -l newuser`
* Grant sudo privileges `usermod -aG sudo newuser` -aG: append to group
* Change recursively folder owner `sudo chown -R myuser:mygroup /path/to/folder`
* Elinks - WWW Browser: `sudo apt install elinks` 
* [tmux](https://lukaszwrobel.pl/blog/tmux-tutorial-split-terminal-windows-easily/) (terminal multiplexer) It enables a number of terminals to be created, accessed, and controlled from a single screen. Use `Ctrl+b "` to split pane horizontally. Use `Ctrl+b %` to split pane vertically. Use `Ctrl+b arrowkey` to switch pane. Use `Ctrl+b+arrowkey` to resize pane. Use `Ctrl+d` to close a pane. 
* [UFW: Uncomplicated Firewall](https://github.com/marcorodas/UbuntuTips/wiki/Apache---Tomcat-8---HTTPS-Configuration#ufw-uncomplicated-firewall)
* [Fail2Ban](https://github.com/marcorodas/UbuntuTips/wiki/Fail2Ban) - `sudo apt install fail2ban` - Scans log files and bans IPs that show the malicious signs

### History scroll
`history | tac | less`
```
473  sudo vi /etc/xen/xend-config.sxp 
474  cat /etc/default/grub 
```
Recall 474 with `!474`

## SSH
* [Create the RSA Key Pair](https://github.com/marcorodas/UbuntuTips/wiki/SSH-Essentials#create-the-rsa-key-pair-local-machine)
* [Copy the public key to Remote Machine](https://github.com/marcorodas/UbuntuTips/wiki/SSH-Essentials#copy-the-public-key-to-remote-machine)
* [Remove passphrase from private key](https://github.com/marcorodas/UbuntuTips/wiki/SSH-Essentials#remove-passphrase-from-private-key)
* [Running a Command on a Remote Server](https://github.com/marcorodas/UbuntuTips/wiki/SSH-Essentials#running-a-single-command-on-a-remote-server)
* [SSH Configuration](https://github.com/marcorodas/UbuntuTips/wiki/SSH-Essentials#ssh-remote-server-configuration)
* [Keeping Connections Alive](https://github.com/marcorodas/UbuntuTips/wiki/SSH-Essentials#keeping-connections-alive)
* [Copy files from/to Remote Server](https://github.com/marcorodas/UbuntuTips/wiki/SSH-Essentials#copy-files-fromto-remote-server)

## Git
* [Change Remote URLs from HTTPS to SSH](https://medium.com/@haydar_ai/learning-how-to-git-using-ssh-instead-of-https-91f09cff72de#0673)

## Utilities
* [wget - Download files from the Web](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#wget---utility-for-download-files-from-the-web)
* [hstr - Bash command history](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#hstr---bash-command-history---github-page)/
* [multitail - Multiple logfiles monitor](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#multitail---multiple-logfiles-monitor)
* [pydf - Space available on filesystems](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#pydf---space-available-on-filesystems)
* [ncdu - NCurses Disk Usage](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#ncdu---ncurses-disk-usage)
* [mc - Midnight commander file manager](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#mc---midnight-commander-file-manager) | [Tutorial](http://www.trembath.co.za/mctutorial.html)
* [htop - An interactive process viewer for Unix](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#htop---an-interactive-process-viewer-for-unix)
* [pstree - Shows the running processes as a tree](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#pstree---shows-the-running-processes-as-a-tree)
* [df - Disk space usage](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#df---disk-space-usage)
* [lsblk - List available block devices](https://github.com/marcorodas/UbuntuTips/wiki/Utilities#lsblk---all-available-block-devices)

### File.io 
* Upload  `curl -F "file=@test.txt" https://file.io` 
* Response `{"success":true,"key":"2ojE41","link":"https://file.io/2ojE41","expiry":"14 days"}`
* Download `wget -O test.txt https://file.io/2ojE41`

## Markdown Language
* [Quick Reference](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Full list of supported languages](https://support.codebasehq.com/articles/tips-tricks/syntax-highlighting-in-markdown)
* [Online IDE](https://stackedit.io/app)