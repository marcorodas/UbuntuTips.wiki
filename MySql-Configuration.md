## Change Default Port (3360)
Edit `sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf`
```properties
port = 3360 # Change 3360 with custom port number
```
`sudo service mysql start`
### Check Port 
`sudo mysql -p`
```sql
SHOW GLOBAL VARIABLES LIKE 'PORT';
```
## Reset Root Pass 
```bash
sudo service mysql stop
sudo mysqld --skip-grant-tables &
sudo mysql -p
```
```sql
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'new_password';
```
```bash
sudo service mysql start
```
## More Info
* [Reset Root Pass | Stackoverflow](https://stackoverflow.com/questions/41645309/mysql-error-access-denied-for-user-rootlocalhost)
* [Reset Root Pass | Official MySql Site](https://dev.mysql.com/doc/refman/8.0/en/resetting-permissions.html)