### 44. NEW PostgreSQL_Репликация postgres

#### Цель:

Научиться настраивать репликацию и создавать резервные копии в СУБД PostgreSQL;

Описание/Пошаговая инструкция выполнения домашнего задания:

Для выполнения домашнего задания используйте методичку


Что нужно сделать?

    настроить hot_standby репликацию с использованием слотов
    настроить правильное резервное копирование

##### Решение:

Запустим стэнд

```bash
vagrant up
```

 После запуска получим  сервер node1  с  базами otus  и otus_test

 ![](database_node1.png)

Так же проверим что у нас настроена  репликация баз на сервер node2 

![](database_node2.png)

Как мы видим список баз явялется идеентичным, что говорит нам о, том что репликация настроена

<details>
<summary><b>После этого заходим на сервер barman  и проверяем, что мы настроили резервное копировнаие баз данных  с node1</b></summary>


```bash
barman@barman:~$ barman cron 
2025-11-10 16:53:32,619 [2933] barman.utils WARNING: Failed opening the requested log file. Using standard error instead.
Starting WAL archiving for server node1
barman@barman:~$ barman check node1
2025-11-10 16:54:30,402 [2947] barman.utils WARNING: Failed opening the requested log file. Using standard error instead.
Server node1:
        PostgreSQL: OK
        superuser or standard user with backup privileges: OK
        PostgreSQL streaming: OK
        wal_level: OK
        replication slot: OK
        directories: OK
        retention policy settings: OK
2025-11-10 16:54:30,953 [2947] barman.server ERROR: Check 'backup maximum age' failed for server 'node1'
        backup maximum age: FAILED (interval provided: 4 days, latest backup age: No available backups)
        backup minimum size: OK (0 B)
        wal maximum age: OK (no last_wal_maximum_age provided)
        wal size: OK (0 B)
        compression settings: OK
        failed backups: OK (there are 0 failed backups)
2025-11-10 16:54:30,962 [2947] barman.server ERROR: Check 'minimum redundancy requirements' failed for server 'node1'
        minimum redundancy requirements: FAILED (have 0 backups, expected at least 1)
        pg_basebackup: OK
        pg_basebackup compatible: OK
        pg_basebackup supports tablespaces mapping: OK
        systemid coherence: OK (no system Id stored on disk)
        pg_receivexlog: OK
        pg_receivexlog compatible: OK
        receive-wal running: OK
        archiver errors: OK
```
</details>

Эти данные сообщают нам , что наш сервер barman успешно соеденился с сервером node1  и готов к работе 

<details>
<summary><b>Выполним резервную копию баз данных с Node1</b></summary>



```bash
barman@barman:~$ barman backup node1
2025-11-10 16:55:24,831 [2964] barman.utils WARNING: Failed opening the requested log file. Using standard error instead.
2025-11-10 16:55:25,227 [2964] barman.server INFO: Ignoring failed check 'backup maximum age' for server 'node1'
2025-11-10 16:55:25,229 [2964] barman.server INFO: Ignoring failed check 'minimum redundancy requirements' for server 'node1'
Starting backup using postgres method for server node1 in /var/lib/barman/node1/base/20251110T165525
2025-11-10 16:55:25,270 [2964] barman.backup INFO: Starting backup using postgres method for server node1 in /var/lib/barman/node1/base/20251110T165525
Backup start at LSN: 0/9000060 (000000010000000000000009, 00000060)
2025-11-10 16:55:25,329 [2964] barman.backup_executor INFO: Backup start at LSN: 0/9000060 (000000010000000000000009, 00000060)
Starting backup copy via pg_basebackup for 20251110T165525
2025-11-10 16:55:25,334 [2964] barman.backup_executor INFO: Starting backup copy via pg_basebackup for 20251110T165525
WARNING: pg_basebackup does not copy the PostgreSQL configuration files that reside outside PGDATA. Please manually backup the following files:
        /etc/postgresql/14/main/postgresql.conf
        /etc/postgresql/14/main/pg_hba.conf
        /etc/postgresql/14/main/pg_ident.conf

2025-11-10 16:55:27,471 [2964] barman.backup_executor WARNING: pg_basebackup does not copy the PostgreSQL configuration files that reside outside PGDATA. Please manually backup the following files:
        /etc/postgresql/14/main/postgresql.conf
        /etc/postgresql/14/main/pg_hba.conf
        /etc/postgresql/14/main/pg_ident.conf

Copy done (time: 2 seconds)
2025-11-10 16:55:27,479 [2964] barman.backup_executor INFO: Copy done (time: 2 seconds)
Finalising the backup.
2025-11-10 16:55:27,486 [2964] barman.backup_executor INFO: Finalising the backup.
This is the first backup for server node1
2025-11-10 16:55:27,563 [2964] barman.backup_executor INFO: This is the first backup for server node1
WAL segments preceding the current backup have been found:
        000000010000000000000004 from server node1 has been removed
2025-11-10 16:55:27,578 [2964] barman.backup_executor INFO:     000000010000000000000004 from server node1 has been removed
        000000010000000000000005 from server node1 has been removed
2025-11-10 16:55:27,583 [2964] barman.backup_executor INFO:     000000010000000000000005 from server node1 has been removed
        000000010000000000000006 from server node1 has been removed
2025-11-10 16:55:27,590 [2964] barman.backup_executor INFO:     000000010000000000000006 from server node1 has been removed
        000000010000000000000007 from server node1 has been removed
2025-11-10 16:55:27,597 [2964] barman.backup_executor INFO:     000000010000000000000007 from server node1 has been removed
        000000010000000000000008 from server node1 has been removed
2025-11-10 16:55:27,605 [2964] barman.backup_executor INFO:     000000010000000000000008 from server node1 has been removed
2025-11-10 16:55:27,644 [2964] barman.postgres INFO: Restore point 'barman_20251110T165525' successfully created
Backup size: 41.8 MiB
2025-11-10 16:55:28,184 [2964] barman.backup INFO: Backup size: 41.8 MiB
Backup end at LSN: 0/B000000 (00000001000000000000000A, 00000000)
2025-11-10 16:55:28,187 [2964] barman.backup INFO: Backup end at LSN: 0/B000000 (00000001000000000000000A, 00000000)
Backup completed (start time: 2025-11-10 16:55:25.339766, elapsed time: 2 seconds)
2025-11-10 16:55:28,190 [2964] barman.backup INFO: Backup completed (start time: 2025-11-10 16:55:25.339766, elapsed time: 2 seconds)
2025-11-10 16:55:28,204 [2964] barman.wal_archiver INFO: Found 2 xlog segments from streaming for node1. Archive all segments in one run.
Processing xlog segments from streaming for node1
        000000010000000000000009
2025-11-10 16:55:28,208 [2964] barman.wal_archiver INFO: Archiving segment 1 of 2 from streaming: node1/000000010000000000000009
        00000001000000000000000A
2025-11-10 16:55:28,484 [2964] barman.wal_archiver INFO: Archiving segment 2 of 2 from streaming: node1/00000001000000000000000A
```
</details>

Резервная копия успешно создана.

Удалим базы данных  с node1

![](drop_database.png)


<details>
<summary><b>И теперь попробуем восстановить базы из резервной копии. </b></summary>

```bash 
barman@barman:~$ barman recover node1 20251110T165525 /var/lib/postgresql/14/main/ --remote-ssh-comman "ssh postgres@192.168.57.11"
2025-11-10 17:05:08,551 [3088] barman.utils WARNING: Failed opening the requested log file. Using standard error instead.
2025-11-10 17:05:08,617 [3088] barman.wal_archiver INFO: No xlog segments found from streaming for node1.
The authenticity of host '192.168.57.11 (192.168.57.11)' can't be established.
ED25519 key fingerprint is SHA256:6oHeJe31QWlbiz1StJq/gseRTYjkXtmYsrAEz83dgCk.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Starting remote restore for server node1 using backup 20251110T165525
2025-11-10 17:05:13,186 [3088] barman.recovery_executor INFO: Starting remote restore for server node1 using backup 20251110T165525
Destination directory: /var/lib/postgresql/14/main/
2025-11-10 17:05:13,190 [3088] barman.recovery_executor INFO: Destination directory: /var/lib/postgresql/14/main/
Remote command: ssh postgres@192.168.57.11
2025-11-10 17:05:13,194 [3088] barman.recovery_executor INFO: Remote command: ssh postgres@192.168.57.11
2025-11-10 17:05:13,619 [3088] barman.recovery_executor WARNING: Unable to retrieve safe horizon time for smart rsync copy: The /var/lib/postgresql/14/main/.barman-recover.info file does not exist
Copying the base backup.
2025-11-10 17:05:14,357 [3088] barman.recovery_executor INFO: Copying the base backup.
2025-11-10 17:05:14,382 [3088] barman.copy_controller INFO: Copy started (safe before None)
2025-11-10 17:05:14,383 [3088] barman.copy_controller INFO: Copy step 1 of 4: [global] analyze PGDATA directory: /var/lib/barman/node1/base/20251110T165525/data/
2025-11-10 17:05:15,133 [3088] barman.copy_controller INFO: Copy step 2 of 4: [global] create destination directories and delete unknown files for PGDATA directory: /var/lib/barman/node1/base/20251110T165525/data/
2025-11-10 17:05:15,779 [3105] barman.copy_controller INFO: Copy step 3 of 4: [bucket 0] starting copy safe files from PGDATA directory: /var/lib/barman/node1/base/20251110T165525/data/
2025-11-10 17:05:17,396 [3105] barman.copy_controller INFO: Copy step 3 of 4: [bucket 0] finished (duration: 1 second) copy safe files from PGDATA directory: /var/lib/barman/node1/base/20251110T165525/data/
2025-11-10 17:05:17,421 [3105] barman.copy_controller INFO: Copy step 4 of 4: [bucket 0] starting copy files with checksum from PGDATA directory: /var/lib/barman/node1/base/20251110T165525/data/
2025-11-10 17:05:17,934 [3105] barman.copy_controller INFO: Copy step 4 of 4: [bucket 0] finished (duration: less than one second) copy files with checksum from PGDATA directory: /var/lib/barman/node1/base/20251110T165525/data/
2025-11-10 17:05:17,941 [3088] barman.copy_controller INFO: Copy finished (safe before None)
Copying required WAL segments.
2025-11-10 17:05:18,444 [3088] barman.recovery_executor INFO: Copying required WAL segments.
2025-11-10 17:05:18,449 [3088] barman.recovery_executor INFO: Starting copy of 1 WAL files 1/1 from WalFileInfo(compression='gzip', name='00000001000000000000000A', size=16468, time=1762793726.9122145) to WalFileInfo(compression='gzip', name='00000001000000000000000A', size=16468, time=1762793726.9122145)
2025-11-10 17:05:19,845 [3088] barman.recovery_executor INFO: Finished copying 1 WAL files.
Generating archive status files
2025-11-10 17:05:19,850 [3088] barman.recovery_executor INFO: Generating archive status files
Identify dangerous settings in destination directory.
2025-11-10 17:05:21,007 [3088] barman.recovery_executor INFO: Identify dangerous settings in destination directory.

WARNING
The following configuration files have not been saved during backup, hence they have not been restored.
You need to manually restore them in order to start the recovered PostgreSQL instance:

    postgresql.conf
    pg_hba.conf
    pg_ident.conf

Recovery completed (start time: 2025-11-10 17:05:08.633177, elapsed time: 12 seconds)

Your PostgreSQL server has been successfully prepared for recovery!
```

</details>

Резервнаная копия успешно восстановлена, мы момжем теперь посмотреть список баз на node1 предватильно перезапустив сервис Postgresql

![](recovery_databases.png)


