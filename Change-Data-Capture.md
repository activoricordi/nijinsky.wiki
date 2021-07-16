
## Debezium

Debezium is a distributed platform 

[debezium example mysql](https://hub.docker.com/r/debezium/example-mysql)

MySQL is an open-source relational database system. It still remains one of the most used structured database. The Change Data Capture can be done using the following methods:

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
