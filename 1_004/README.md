### Запустить новую группу консьюмеров readers
`kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic hello --group readers`  
`kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group readers`  
![](desc-1.png)
LAG = 0, для группы консьюмеров нет новых сообщений

### Добавить 10 новых сообщений в топик hello
`kafka-console-producer.sh --bootstrap-server localhost:9092 --topic hello`  
`kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group readers`  
![](desc-2.png)
LAG = 10, появилось 10 новых сообщений для группы консьюмеров

### Считать все новые сообщения группой консьюмеров readers
`kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic hello --group readers`  
![](consumer.png)
`kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group readers`  
![](desc-3.png)
LAG = 0, все новые сообщения были прочитаны

### Считать часть сообщений новой группой консьюмеров other-readers
`kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic hello --group other-readers --from-beginning --max-messages 5`  
![](other.png)
`kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group other-readers`  
![](desc-4.png)
LAG = 20 (6 + 4 + 10), отличается от LAG группы readers, т.к у разных групп консьюмеров свои офсеты

### Список групп консьюмеров
`kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list`  
![](list.png)

### Объяснение вывода describe
Офсеты принадлежат группе консьюмеров и каждая группа консьюмеров имеет свои офсеты, которые хранятся в системном топике `__consumer_offsets`
- CURRENT-OFFSET - текущий офсет группы консьюмеров в данной партиции
- LOG-END-OFFSET - оффсет следующего сообщения в данной партиции
- LAG - количество непрочитанных сообщений партиции в рамках группы консьюмеров
- CONSUMER-ID - идентификатор активного консьюмера группы читающего сообщения из данной партиции
