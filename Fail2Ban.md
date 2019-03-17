![fail2ban_logo](https://www.fail2ban.org/fail2ban_logo.png)  
Scans log files and bans IPs that show the malicious signs. Version: `fail2ban-client version`  



## Configuring Fail2Ban to Monitor Apache Logs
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
logpath  = /var/log/apache*/*error.log
maxretry = 6
...
```
## More info
* [Using fail2ban](https://www.linode.com/docs/security/using-fail2ban-for-security/)
* [DigitalOcean Protect Apache with fail2ban](https://www.digitalocean.com/community/tutorials/how-to-protect-an-apache-server-with-fail2ban-on-ubuntu-14-04)
* [Man Jail](https://www.systutorials.com/docs/linux/man/5-jail.conf/)
* [Action Variables](https://serverfault.com/questions/588502/how-to-use-so-called-action-variables-in-fail2ban)
