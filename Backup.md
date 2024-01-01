A backup of the database and media files is created each day.
You can also manually trigger a backup on the server by running
```shell
/home/monitoring/backup.sh production
```
The files are backed up to `/data/LocalZero/DB_BACKUPS/<testing|production>` on the server.