# Репликация

## Конфиги

**slave.cnf**
```
[mysqld]
binlog-format = ROW
binlog-checksum = crc32
gtid-mode = on
log-slave-updates = true
enforce-gtid-consistency = true
replicate-do-db = database
slave_net_timeout = 3600

#for slave
#read_only = ON
#super_read_only = ON
```

## Зарпосы
**Создать ридонли пользователя**
```
GRANT SELECT ON database_name.* TO 'read-only_user_name'@'host_name or IP_address' IDENTIFIED BY 'password';
```

