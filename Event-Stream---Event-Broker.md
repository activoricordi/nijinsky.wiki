## Apache Kafka

Apache Kafka is an open-source distributed event stream or event broker. It lets producers to produce new events and it allows multiple consumer to subscribe to events.

### Channel Operations

#### Publish

**publish** means publish an event to the channel and this application will receive it

#### Subscribe

### Example

#### Basic Kafka

This basic docker-compose allows to install a local kafka development environment setup. 

```yaml
# Local Kafka development environment setup
# ref: https://github.com/simplesteph/kafka-stack-docker-compose/blob/master/full-stack.yml
version: '3'

services:
 
  # Confluent Docker Image for Zookeeper
  zookeeper:
    image: confluentinc/cp-zookeeper:6.2.0
    restart: unless-stopped
    hostname: zookeeper
    ports:
      - "2181:2181"
    environment:
        ZOO_MY_ID: 1
        ZOO_PORT: 2181
        ZOO_SERVERS: server.1=zookeeper:2888:3888
    volumes:
      - ./full-stack/zookeeper/data:/data
      - ./full-stack/zookeeper/datalog:/datalog


  kafka:
    image: confluentinc/cp-kafka:6.2.0
    hostname: kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_ADVERTISED_LISTENERS: LISTENER_DOCKER_INTERNAL://kafka:19092,LISTENER_DOCKER_EXTERNAL://${DOCKER_HOST_IP:-127.0.0.1}:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: LISTENER_DOCKER_INTERNAL:PLAINTEXT,LISTENER_DOCKER_EXTERNAL:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: LISTENER_DOCKER_INTERNAL
      KAFKA_ZOOKEEPER_CONNECT: "zookeeper:2181"
      KAFKA_BROKER_ID: 1
      KAFKA_LOG4J_LOGGERS: "kafka.controller=INFO,kafka.producer.async.DefaultEventHandler=INFO,state.change.logger=INFO"
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    volumes:
      - ./full-stack/kafka/data:/var/lib/kafka/data
    depends_on:
      - zookeeper
```

