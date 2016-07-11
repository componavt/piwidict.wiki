# Introduction #

Let's import the parsed Wiktionary database into local MySQL database. 

And let's provide an access to this database from PHP-code.

## MySQL ##
Download the latest file with database from [Wikokit](http://whinger.krc.karelia.ru/soft/wikokit/index.html). Select Russian Wiktionary or English Wiktionary. Unzip it, e.g. to:
```
/ruwikt20160210_parsed.sql
```

```
$ mysql -u root -p
mysql$ CREATE DATABASE ruwikt20160210_parsed;
mysql$ USE ruwikt20160210_parsed;
mysql$ CHARSET binary;
mysql$ SOURCE /ruwikt20160210_parsed.sql
```

### Grant privilegies ###

Piwidict works with two users in MySQL:
  * **pw_user** can read information from the database;
  * **pw_admin** can edit the database.

Add users to the MySQL database. Grant privileges at database levels. Open MySQL command-line and run commands:
```
mysql>
DROP user 'pw_user'@'localhost';
DROP user 'pw_admin'@'localhost';

CREATE USER 'pw_user'@'localhost' IDENTIFIED BY 'pass1';
CREATE USER 'pw_admin'@'localhost' IDENTIFIED BY 'pass2';

GRANT SELECT ON ruwikt20160210_parsed.* TO pw_user@'%' identified by 'pass1';
GRANT SELECT, INSERT, UPDATE, CREATE, DROP, INDEX ON ruwikt20160210_parsed.* To 'pw_admin'@'localhost' IDENTIFIED BY 'pass2';
FLUSH PRIVILEGES;
```