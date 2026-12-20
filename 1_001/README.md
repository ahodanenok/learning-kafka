
`sudo apt update`  
`sudo apt install -y openjdk-21-jdk`
![](jdk.png)

`wget https://downloads.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz`
`sudo tar -xzf kafka_2.13-4.4.0.tgz -C /opt`  
`sudo ln -s /opt/kafka_2.13-4.4.0 /opt/kafka`  
`ls /opt/kafka/bin | head -40`  
![](k.png)  
`ls /opt/kafka/config`  
![](cfg.png)

`echo 'export PATH=$PATH:/opt/kafka/bin' >> ~/.bashrc`  
`source ~/.bashrc`  
`kafka-topics.sh --version`
![](v.png)
