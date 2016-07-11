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

