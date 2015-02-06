In practice, the JMS can use any database that is supported by the Django framework. We would recommend MySQL as this is what we used during development and testing. If you haven't got MySQL server installed, you will need to install it. On Ubuntu, MySQL server can be installed as follows:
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
CREATE USER 'jms'@'localhost' IDENTIFIED BY 'password'
GRANT ALL PRIVILEGES ON JMS . * TO 'jms'@'localhost';
``` 

Remember the database name, username, and password as you will need to enter these details into the settings.py file of the JMS django project.