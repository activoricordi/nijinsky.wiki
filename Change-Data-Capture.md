
## Debezium

Debezium is a distributed platform for Change Data Capture (CDC). Change Data Capture (CDC) is a technique used to track row-level changes in database tables in response to create, update and delete operations. Debezium tap into row-level changes in database tables and convert them into event streams. These event streams are then sent to a Event Broker. For instance, if we want to setup a change data capture system using PostgreSQL and Debezium, it will use the Debezium PostgrSQL connector. This connector stream database modifications from PostgreSQL to Event Broker topics (Kafka API). These topics could be found at Apache Kafka or Azure Event Hubs.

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
