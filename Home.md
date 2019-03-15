## Apache Tomcat 8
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

## Let's Encrypt Client
```bash
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python-certbot-apache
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

## Markdown Language
* [Quick Reference](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Full list of supported languages](https://support.codebasehq.com/articles/tips-tricks/syntax-highlighting-in-markdown)
