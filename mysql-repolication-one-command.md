https://linuxize.com/post/how-to-back-up-and-restore-mysql-databases-with-mysqldump/



````
mysqldump -u root -p --all-databases > all_databases.sql

mysql --one-database database_name < all_databases.sql

```