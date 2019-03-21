```bash
sudo service mysql stop
sudo mysqld --skip-grant-tables &
sudo mysql -p
```
```sql
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'new_password';
```
## More Info
[Access Denied root@localhost](https://stackoverflow.com/questions/41645309/mysql-error-access-denied-for-user-rootlocalhost)