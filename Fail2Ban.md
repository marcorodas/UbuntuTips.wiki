![fail2ban_logo](https://www.fail2ban.org/fail2ban_logo.png)  
Scans log files and bans IPs that show the malicious signs. Version: `fail2ban-client version`  

## Configuration for the fail2ban server
```
/var/log/fail2ban.log  
```
```
/etc/fail2ban/
├── action.d 
│   └── *.conf      Actions defining the commands for banning and unbanning of IP address
├── fail2ban.conf   Fail2Ban global configuration
├── fail2ban.d
│   └── *.conf      Aditional configuration
├── fail2ban.local  fail2ban.conf customization
├── filter.d
│   └── *.conf      Filters specifying how to detect authentication failures
├── jail.conf       Jails defining combinations of Filters with Actions.
├── jail.d
│   └── *.conf      Aditional jails
│   └── *.local     Aditional custom jails
├── paths-*.conf    Common paths as action variables. Using python's string interpolation. %(variable)s
└── jail.local      jail.conf customization

```
* *.conf files should remain unchanged to ease upgrades
* *.local  files are customizations of *.conf files

## Configuring Fail2Ban to Monitor Logs
### Configure jail.local
Keep `jail.conf` untouched for future updates. Copy as `jail.local` to override settings. 
```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```
### Jail configurations
Set `enabled  = true`
```ini
...
[sshd]
enabled  = true
...
[apache]
enabled  = true
port     = http,https
filter   = apache-auth
logpath  = %(apache_error_log)s
maxretry = 6
...
```
### Testing
Dump the current configuration
```bash
fail2ban-client -d
```
Jail Status
```bash
fail2ban-client status sshd
```
Test a log line with regular expression
```bash
fail2ban-regex 'Jul 18 12:13:01 [1.2.3.4] authentication failed' '\[<HOST>\] authentication failed'
```
Test a log file with filter
```bash
fail2ban-regex /var/log/auth.log /etc/fail2ban/filter.d/sshd.conf
```
#### Check /var/log/daemon.log is generated
```bash
nano /etc/rsyslog.d/50-default.conf
```
Uncomment
```
daemon.*      -/var/log/daemon.log   
```
Restart rsyslog
```
service rsyslog restart
```
## Restart and parses the configuration files again
```bash
fail2ban-client reload
``` 
## More info
* [Using fail2ban](https://www.linode.com/docs/security/using-fail2ban-for-security/)
* [DigitalOcean Protect Apache with fail2ban](https://www.digitalocean.com/community/tutorials/how-to-protect-an-apache-server-with-fail2ban-on-ubuntu-14-04)
* [Man Jail](https://www.systutorials.com/docs/linux/man/5-jail.conf/)
* [Action Variables](https://serverfault.com/questions/588502/how-to-use-so-called-action-variables-in-fail2ban)
* [fail2ban-client commands](http://www.fail2ban.org/wiki/index.php/Commands)
* [Como consultar y analizar los logs de Fail2ban](https://geekland.eu/como-consultar-logs-de-fail2ban)