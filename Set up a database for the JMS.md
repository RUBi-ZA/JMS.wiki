The JMS uses a MySQL database backend. If you haven't got MySQL server installed, you will need to install it. On Ubuntu, MySQL server can be installed as follows:
``` bash
sudo apt-get install -y mysql-server
```
You will be prompted to enter in a root password during installation. Remember this password as you will need it to connect to the MySQL server in the next step. 

Once MySQL server has installed, connect to the server and create a database and database user for the JMS:
``` bash
mysql -u root -p
```
``` sql
CREATE DATABASE JMS
CREATE USER 'username'@'localhost' IDENTIFIED BY 'password'
GRANT ALL PRIVILEGES ON JMS . * TO 'username'@'localhost';
``` 

Remember the database name, username, and password as you will need to enter these details into the settings.py file of the JMS django project.