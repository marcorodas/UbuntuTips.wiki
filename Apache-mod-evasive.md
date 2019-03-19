## Config
```bash
touch /var/log/mod_evasive
nano /etc/apache2/mods-enabled/evasive.conf
```
```properties
DOSHashTableSize    2048   # Size hash table
DOSPageCount        20     # Max requests from the same IP to the same page in DOSPageInterval seconds
DOSSiteCount        50     # Max requests from the same IP to any page in DOSSiteInterval seconds
DOSPageInterval     1      
DOSSiteInterval     2
DOSBlockingPeriod   10     # Seconds to ban an IP

#DOSWhitelist
#DOSEmailNotify      you@yourdomain.com
#DOSSystemCommand    "su - someuser -c '/sbin/... %s ...'"
DOSLogDir           "/var/log/mod_evasive"
```
```bash
service apache2 restart
```
## Test with ApacheBench
Apache includes Apache HTTP server benchmarking tool
```bash
ab -n100 -c5 http://{ip}:80/
```