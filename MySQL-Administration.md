Backup existing MySQL database with its data and TABLE&VIEW objects 
```
 mysqldump -u root -ppassword --routines --add-drop-table ingenuity > ingenuity.sql
```
    
Backup script with compression 
```
 #!/bin/bash
 datevar=`date +%Y_%m_%d`
 bkfile="mobileapps_${datevar}.sql"
 mysqldump -u root -ppassword --routines --add-drop-table mobileapps > $bkfile
 #compress type 1
 tar -czvf $bkfile.tar.gz $bkfile
 #compress type 2
 gzip $bkfile
 #deploy this script in crontab with following command (script will be opened with default editor vi or vim)
 # crontab -e
 #to list existing scheduled jobs
 # crontab -l
```

    
Create new destination database name called iid, and restore the database to destination database 
```
 mysql -u root -p iid < ingenuity.sql
 mysql> CREATE USER 'monty'@'localhost' IDENTIFIED BY 'some_pass';
 mysql> GRANT ALL PRIVILEGES ON *.* TO 'monty'@'localhost'
    ->     WITH GRANT OPTION;
 mysql> CREATE USER 'monty'@'%' IDENTIFIED BY 'some_pass';
 mysql> GRANT ALL PRIVILEGES ON *.* TO 'monty'@'%'
    ->     WITH GRANT OPTION;
 mysql> CREATE USER 'admin'@'localhost';
 mysql> GRANT RELOAD,PROCESS ON *.* TO 'admin'@'localhost';
 mysql> CREATE USER 'dummy'@'localhost';
```
    
Create user and grant its with privileges 
```
 CREATE DATABASE mydb;
 CREATE USER myuser@localhost;
 SET PASSWORD FOR myuser@localhost= PASSWORD("password");
 GRANT ALL PRIVILEGES ON mydb.* TO myuser@localhost IDENTIFIED BY 'password';
 FLUSH PRIVILEGES;
```