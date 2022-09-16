Download the kafka binaries and then add the kafka bin path to the PATH in .bashrc or .zshrc (to add the path permanently). Once this is done we could use the kafka.

![image](https://user-images.githubusercontent.com/69865283/190543296-77fdc7d9-86c6-4c5a-adbb-f6c78b16669f.png)


## We can start kafka in 2 ways.

1. With ZooKeeper
2. Without ZooKeeper (KRaft mode)

### With ZooKeeper


**Starting the zookeeper.**

```zookeeper-server-start.sh ~/Desktop/kafka_2.13-3.2.1/config/zookeeper.properties```

> zookeeper server start command with the properties file.

![image](https://user-images.githubusercontent.com/69865283/190542986-afb3546e-e035-4e0a-84bd-3d329258a4df.png)


Once the Zookeeper is started keep that terminal running. Open new terminal to start the kafka server.

**Starting Kafka Server (Broker)**

```kafka-server-start.sh ~/Desktop/kafka_2.13-3.2.1/config/server.properties```

> kafka-server-star with its properties file,

![image](https://user-images.githubusercontent.com/69865283/190544510-5f0285fc-634f-4e71-baa5-b5f10602ffb3.png)


Kafka server port (by default)

![image](https://user-images.githubusercontent.com/69865283/190544777-78ca08ad-3cfb-4619-b0ab-8a8d4d463f97.png)


**_Optionally we could change the logs dir for the Zookeeper and Kafka Server (Broker) in the respective properties files_**

![image](https://user-images.githubusercontent.com/69865283/190545295-28e361a5-cb39-4f74-9767-5e3832085f62.png)

Edit the properties files with the path you desired and then start the Zookeeper and the kafka server using tha properties files.

(We can start as many Kafka Servers(Brokers/Kafka Nodes) we want in the Kafka Cluster)

> A Kafka cluster is made up of multiple Kafka Brokers. Each Kafka Broker has a unique ID (number). Kafka Brokers contain topic log partitions. Connecting to one broker bootstraps a client to the entire Kafka cluster. For failover, you want to start with at least three to five brokers. A Kafka cluster can have, 10, 100, or 1,000 brokers in a cluster if needed.

**Now we are ready to use  the kafka**




