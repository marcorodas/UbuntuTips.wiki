### Note
Be sure that the page you specify does not begin with a number (i.e.: 404.jsp). This because, according to Java Syntax, you cannot start a class name with a number.
### Structure
```bash
/var/lib/tomcat8
└── webapps
	└── ROOT
	    ├── error403.jsp
	    ├── error404.jsp
	    └── error500.jsp
```
### Configuration
```bash
sudo nano /etc/tomcat8/web.xml
```
```xml
...
	<error-page>
		<error-code>404</error-code>
		<location>/error404.jsp</location>
	</error-page>
	<error-page>
		<error-code>403</error-code>
		<location>/error403.jsp</location>
	</error-page>
	<error-page>
		<error-code>500</error-code>
		<location>/error500.jsp</location>
	</error-page>

</web-app>
```