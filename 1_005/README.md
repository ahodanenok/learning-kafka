
`docker compose up -d`  
![](up.png)  

`docker compose logs kafka`  
```
kafka-1  | [2026-12-31 08:08:34,222] INFO [KafkaRaftServer nodeId=0] Kafka Server started (kafka.server.KafkaRaftServer)
```

`docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --topic compose-test`  
```
Created topic compose-test.
```

`docker run --rm --network 005-compose-single_default --entrypoint /opt/kafka/bin/kafka-topics.sh apache/kafka:4.4.0 --bootstrap-server kafka:9092 --list`  
```
compose-test
```
---
KAFKA_ADVERTISED_LISTENERS (advertised.listeners) на узле нужен для предоставления клиентам и другим узлам кластера адресов, по которым к нему можно подключиться. KAFKA_LISTENERS (listeners) определяет интерфейсы и порты, которые слушает узел, и они не всегда будут содержать адреса доступные клиентам (например, 0.0.0.0), поэтому используют KAFKA_ADVERTISED_LISTENERS для управления тем, какие адреса будут использовать клиенты для подключения
