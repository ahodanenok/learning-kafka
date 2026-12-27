## Создать топик hello  
`kafka-topics.sh --bootstrap-server localhost:9092 --create --topic hello --partitions 3 --replication-factor 1`  
![](hello.png)
**Partition** - часть топика в которой хранится часть его сообщений. Топик hello был создан с `--partitions 3`, поэтому для него создано 3 партиции - 0, 1, 2  
**Leader** - id брокера, принимающего запросы чтения, записи сообщений для партиции  
**Replicas** - id брокеров содержащих копии партиции. Топик hello создан с `--replication-factor 1`, поэтому каждая партиция хранится только в одном экземляре  
**Isr** - id брокеров с репликами партиции не отстающие от лидера партиции по сообщениям (in-sync replicas)  

## Консьюмер/продюсер hello

### отправить без ключей
`kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic hello --from-beginning`  
`kafka-console-producer.sh --bootstrap-server localhost:9092 --topic hello`  
![](producer-consumer.png)

### отправить с ключами
`kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic hello --property print.key=true --property print.partition=true`  
`kafka-console-producer.sh --bootstrap-server localhost:9092 --topic hello --property parse.key=true --property key.separator=:`  
![](with-keys.png)
Все сообщения с одинаковым ключом попадают в одну и ту же партицию

Поскольку не указан `--from-beginning`, консьюмер начинает выводить только новые сообщения, отправленные после его запуска (latest), и выведенные ранее не выводятся снова. При указании `--from-beginning` консьюмер выведет все сообщения с самого начала:
![](from-beginning.png)
