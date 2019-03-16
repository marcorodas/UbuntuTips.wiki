![fail2ban_logo](https://www.fail2ban.org/fail2ban_logo.png)  
Scans log files and bans IPs that show the malicious signs. Version: `fail2ban-client version`  
## Configuring Fail2Ban to Monitor Apache Logs
### Configure fail2ban.local
Keeps `fail2ban.conf` untouched. Copy as `fail2ban.local` file to override any settings. 
```bash
sudo cp /etc/fail2ban/fail2ban.conf /etc/fail2ban/fail2ban.local
sudo nano /etc/fail2ban/fail2ban.local
```
Set loglevel to ERROR
```
...
loglevel = ERROR
```
### Configure jail.local
Keeps `jail.conf` untouched. Copy as `jail.local` file to override any settings. 
```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```
Avoid locking yourself out
```
[DEFAULT]
...
ignoreip = 127.0.0.1/8 your_home_IP
```