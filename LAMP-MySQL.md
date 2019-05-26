The following commands were run inside local LAMP/MySQL:

CREATE DATABASE laraveltestdb;

USE laraveltestdb;

CREATE USER 'laraveluser1'@'localhost' IDENTIFIED BY 'pass12word34';

GRANT ALL PRIVILEGES ON *.* TO 'laraveluser1'@'localhost';

The .env file in projects folder was modified as follows:

DB_CONNECTION = mysql
...
DB_DATABASE = laraveltestdb
DB_USERNAME = laraveluser1
DB_PASSWORD = pass12word34
