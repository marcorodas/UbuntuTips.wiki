![fail2ban_logo](https://www.fail2ban.org/fail2ban_logo.png)  
Scans log files and bans IPs that show the malicious signs. Version: `fail2ban-client version`  
## Configuring Fail2Ban to Monitor Apache Logs
Create a `.local` file to override any settings. `.conf` keeps untouched.
```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```
