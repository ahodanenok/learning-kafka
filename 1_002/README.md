Выключить автоматическое создание топиков  
`sudo echo | sudo tee -a /opt/kafka/config/server.properties`  
`sudo echo 'auto.create.topics.enabled=false' | sudo tee -a /opt/kafka/config/server.properties`  
![](auto-create.png)  

Сделать владельцем папки с кафкой пользователя learning  
`sudo chown -R learning:learning /opt/kafka/`  

Перенести хранилище данных в постоянную папку  
`sudo mkdir -p /var/lib/kafka/data`  
`sudo chown -R learning:learning /var/lib/kafka`  
`nano /opt/kafka/config/server.properties`
`log.dirs=/var/lib/kafka/data`  

Форматировать хранилище данных  
`KAFKA_CLUSTER_ID=$(kafka-storage.sh random-uuid)`  
`kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c /opt/kafka/config/server.properties`  
![](storage.png)  

Запустить кафка вручную  
`kafka-server-start.sh /opt/kafka/config/server.properties`  
![](start.png)  

Настроить кафка сервиса  
`sudo nano /etc/systemd/system/kafka/service`  
![](service-config.png)

Запустить кафка сервис  
`sudo systemctl daemon-reload && sudo systemctl enable --now kafka`  
![](service-start.png)
