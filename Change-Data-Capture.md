
## Debezium

Debezium is a distributed platform 

[debezium example mysql](https://hub.docker.com/r/debezium/example-mysql)

The latest available version is debezium/example-mysql:1.5

```yaml
# Use  debezium/example-mysql:${DEBEZIUM_VERSION} or debezium/example-mysql:1.5
mysql:
  image: debezium/example-mysql:1.5
  ports:
   - 3306:3306
  environment:
   - MYSQL_ROOT_PASSWORD=debezium
   - MYSQL_USER=mysqluser
   - MYSQL_PASSWORD=mysqlpw
```
