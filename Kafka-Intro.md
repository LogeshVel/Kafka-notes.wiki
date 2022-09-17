Kafka consists of Records, Topics, Consumers, Producers, Brokers, Logs, Partitions, and Clusters. 

* Records can have key (optional), value and timestamp. Kafka Records are immutable. 
* A Kafka Topic is a stream of records ("/orders", "/user-signups"). You can think of a Topic as a feed name. A topic has a Log which is the topic’s storage on disk. 
* A Topic Log is broken up into partitions and segments. 
* The Kafka Producer API is used to produce streams of data records. 
* The Kafka Consumer API is used to consume a stream of records from Kafka. 
* A Broker is a Kafka server that runs in a Kafka Cluster. Kafka Brokers form a cluster. 
* The Kafka Cluster consists of many Kafka Brokers on many servers. Broker sometimes refer to more of a logical system or as Kafka as a whole.


![image](https://user-images.githubusercontent.com/69865283/190837553-eafbab0d-99c9-42a3-8680-09c373745859.png)

**_Kafka produce message once consumed many times (by many consumers)_** the main difference between the Pub/Sub model and the Kafka is that in **_Pub/Sub model the message is pushed to the consumer by the broker where as in Kafka only the consumer reads the message from the Broker_**