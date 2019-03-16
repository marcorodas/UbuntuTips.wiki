## Install Apache Tomcat 8
```bash
sudo apt install apache2 openjdk-8-jre tomcat8
```

## Server Name For 'mydomain.com'
```bash
sudo nano /etc/apache2/apache2.conf
```
```apacheconf
...
#Global configuration
ServerName mydomain.com
...
```
###### Test Config File: [apachectl](http://httpd.apache.org/docs/2.2/programs/apachectl.html)
```bash
apachectl configtest
```
***
![Certbot](https://it.izero.fr/wp-content/uploads/2019/01/img_5c3237287a97a.png)  
## Certbot For Apache
Automatically enable HTTPS on your website with EFF's Certbot, deploying Let's Encrypt certificates.
### Install
```bash
sudo add-apt-repository ppa:certbot/certbot
sudo apt update
sudo apt install python-certbot-apache
```
### TLS Certificate Set Up For 'mydomain.com'
```bash
sudo certbot --apache -d mydomain.com
```
###### Generated Files:
```bash
/etc/letsencrypt/live
├── README
└── mydomain.com
	├── cert.pem
	├── chain.pem
	├── fullchain.pem
	└── privkey.pem
/etc/cron.d
└── certbot
```

###### Test Cron:
```bash
sudo certbot renew --dry-run
```

***
![mod_jk](https://tomcat.apache.org/connectors-doc-archive/jk2/images/mod_jk.jpg)  
## Mod_jk: Apache Tomcat Connector
mod_jk is an Apache module used to connect with Tomcat using the Apache JServ Protocol (AJP).

#### Install Apache Module mod_jk
```bash
sudo apt install libapache2-mod-jk
```
#### Check installation:
###### Locate JAVA:
```bash
update-java-alternatives --list
```
###### Check tomcat_home and java_home:
```bash
sudo nano /etc/libapache2-mod-jk/workers.properties
```
```properties
...
workers.tomcat_home=/usr/share/tomcat8
...
workers.java_home=/usr/lib/jvm/java-8-openjdk-amd64
...
workers.list=ajp13_worker
...
```
#### Enable Tomcat AJP:
```bash
sudo nano /etc/tomcat8/server.xml
```
###### Uncomment:
```xml
<Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />
```
#### Configure Apache Virtual Host:
###### Check Virtual Host Configuration:
```bash
sudo apache2ctl -S
```
```
Virtual Host Configuration:
*:443 mydomain.com (/etc/apache2/sites-enabled/000-default-le-ssl.conf:2)
*:80  mydomain.com (/etc/apache2/sites-enabled/000-default.conf:1)
```
###### Use mod_jk's JkMount directive:
General structure of a JkMount directive: `JkMount <URL prefix> <Worker name>`
```bash
sudo nano /etc/apache2/sites-enabled/000-default-le-ssl.conf
```
```apacheconf
<VirtualHost *:443>
  ...
  JkMount /*.jsp ajp13_worker
  JKMount /myprefix* ajp13_worker  
  ...
</VirtualHost>
```
```bash
apachectl configtest
```
#### Restart:
```bash
sudo service apache2 restart
sudo service tomcat8 restart
```
***
![UFW](http://4.bp.blogspot.com/-i7st_rO8uW4/VZ-TlypYMQI/AAAAAAAAF8U/GNY_Ctmyo_g/s1600/firewall%2Blogo.png)
## UFW: Uncomplicated Firewall
```
ufw reset
ufw allow OpenSSH
ufw allow 'Apache Full'
ufw allow mysql
ufw enable
```
Command | Description
--- | ---
`ufw app list`| Show applications profiles that UFW knows about and can use
`ufw reset`| Reset to default settings
`ufw status verbose`| Check the status of UFW
`ufw enable`| Turn it on
`ufw disable`| Turn it off
`ufw delete allow ssh`| Delete ssh rule

## Markdown Language
* [Quick Reference](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Full list of supported languages](https://support.codebasehq.com/articles/tips-tricks/syntax-highlighting-in-markdown)
* [Online IDE](https://stackedit.io/app)