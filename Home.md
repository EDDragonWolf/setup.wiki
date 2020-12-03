# Setup MySQL user

## Open MySQL Data Source container
```bash
sudo docker exec -t -i redash_mysql_datasource_1 /bin/bash
```

## Run MySQL console:
```bash
mysql -u root -p
```

## Create the user for Redash.io:
```bash
CREATE USER 'redash'@'localhost' IDENTIFIED WITH mysql_native_password BY 'qwerty';
CREATE USER 'redash'@'%' IDENTIFIED WITH mysql_native_password BY 'qwerty';

GRANT ALL ON *.* TO 'redash'@'localhost';
GRANT ALL ON *.* TO 'redash'@'%';
```