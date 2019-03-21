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
* [Stackoverflow](https://stackoverflow.com/questions/41645309/mysql-error-access-denied-for-user-rootlocalhost)
* [Official MySql Site](https://dev.mysql.com/doc/refman/8.0/en/resetting-permissions.html)