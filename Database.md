### Allow Remote Access to a MySQL Database

If you don’t have a database, you will need one to start. Log in to MySQL first with the following command:
<pre>
osboxes@osboxes:~$ sudo mysql -u root -p
</pre>

Once you login, create a new database named testdb using the following command:
<pre>mysql> CREATE DATABASE testdb;</pre>
 
Next, create a new user named testuser using the following command:
<pre>mysql> CREATE USER ‘testuser’@’10.0.2.15’ IDENTIFIED BY ‘password’;</pre>

Next, grant remote user access to a new database created using the following command:
<pre>mysql> GRANT ALL PRIVILEGES ON testdb.* TO ‘testuser’@’10.0.2.15’ WITH GRANT OPTION;</pre>
 

Next, flush the privileges with the following command:
<pre>mysql> FLUSH PRIVILEGES;</pre>
 

Next, verify the privileges you have been granted using this command:
<pre>mysql> SHOW GRANTS FOR ‘testuser’@’10.0.2.15’;</pre>
 