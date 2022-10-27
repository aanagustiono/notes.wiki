### Allow Remote Access to a MySQL Database


<pre>
# If you don’t have a database, you will need one to start. Log in to MySQL first with the following command:
osboxes@osboxes:~$ sudo mysql -u root -p

# Once you login, create a new database named testdb using the following command:
mysql> CREATE DATABASE testdb;
 
# Next, create a new user named testuser using the following command:
mysql> CREATE USER ‘testuser’@’10.0.2.15’ IDENTIFIED BY ‘password’;

# Next, grant remote user access to a new database created using the following command:
mysql> GRANT ALL PRIVILEGES ON testdb.* TO ‘testuser’@’10.0.2.15’ WITH GRANT OPTION;
 
# Next, flush the privileges with the following command:
mysql> FLUSH PRIVILEGES;
 
# Next, verify the privileges you have been granted using this command:
mysql> SHOW GRANTS FOR ‘testuser’@’10.0.2.15’;
</pre>
### Example Create user and craete rule 
<pre>
root@master:/etc/mysql/mariadb.conf.d# mysql
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 31
Server version: 10.6.7-MariaDB-2ubuntu1.1 Ubuntu 22.04

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> CREATE USER 'ants'@'%' IDENTIFIED BY 'scythe!';
Query OK, 0 rows affected (0.005 sec)

MariaDB [(none)]> CREATE USER 'root'@'%' IDENTIFIED BY 'scythe!';
Query OK, 0 rows affected (0.001 sec)

MariaDB [(none)]> GRANT ALL PRIVILEGES ON *.* TO 'ants'@'%' WITH GRANT OPTION;
Query OK, 0 rows affected (0.004 sec)

MariaDB [(none)]> GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;
Query OK, 0 rows affected (0.001 sec)

MariaDB [(none)]> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.002 sec)
</pre>