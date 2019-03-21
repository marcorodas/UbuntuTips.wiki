## Change Default Port (3360)
Edit `sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf`
```properties
port = 3360 # Change 3360 with custom port number
```
`sudo service mysql start`

#### Check Port 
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
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'new_password';
FLUSH PRIVILEGES;
```
`sudo service mysql restart`

## Root Access from all Hosts
Edit `sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf`
```properties
#bind-address = 127.0.0.1 
```
`sudo mysql -p`
```sql
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
```
`sudo service mysql restart`

## More Info
* [Reset Root Pass | Stackoverflow](https://stackoverflow.com/questions/41645309/mysql-error-access-denied-for-user-rootlocalhost)
* [Reset Root Pass | Official MySql Site](https://dev.mysql.com/doc/refman/8.0/en/resetting-permissions.html)