## Apache
Web apps
```
/var/www/html/
└── index.html
```
Configuration
```
/etc/apache2
├── apache2.conf
├── conf-enabled
|	└── security.conf
├── envvars
└── sites-enabled
	├── 000-default.conf
	└── 000-default-le-ssl.conf
```
Log
```
/var/log/apache2
└── error.log
```
## Tomcat 8
### CATALINA_HOME
```
/usr/share/tomcat8 
├── bin
│   ├── catalina.sh
│   ├── shutdown.sh
│   └── startup.sh
└── lib
```
### CATALINA_BASE
```
/var/lib/tomcat8
├── conf -> /etc/tomcat8
│	├── server.xml
│	├── tomcat-users.xml
│	└── web.xml
├── logs -> ../../log/tomcat8
├── webapps
└── work -> ../../cache/tomcat8
```