
![image](https://user-images.githubusercontent.com/69865283/191538612-b5399e30-748c-4d2b-bdd2-3b15063807e1.png)

![image](https://user-images.githubusercontent.com/69865283/191539128-ca7b0132-1fb1-4fdd-b503-d738ca13e16c.png)



![image](https://user-images.githubusercontent.com/69865283/190842099-d7192d45-04df-4f87-b107-1e9986b67469.png)


Kafka consists of Records, Topics, Consumers, Producers, Brokers, Logs, Partitions, and Clusters. 

* Records can have key (optional), value and timestamp. Kafka Records are immutable. 
* A Kafka Topic is a stream of records ("/orders", "/user-signups"). You can think of a Topic as a feed name. A topic has a Log which is the topic’s storage on disk. 
* A Topic Log is broken up into partitions and segments. 
* The Kafka Producer API is used to produce streams of data records. 
* The Kafka Consumer API is used to consume a stream of records from Kafka. 
* A Broker is a Kafka server that runs in a Kafka Cluster. Kafka Brokers form a cluster. 
* The Kafka Cluster consists of many Kafka Brokers on many servers. Broker sometimes refer to more of a logical system or as Kafka as a whole.

![image](https://user-images.githubusercontent.com/69865283/190841603-a9185885-781e-4432-aef7-bacefb435df4.png)


> Every broker on a Kafka cluster is also named a Bootstrap Server. All brokers have the metadata required for the clients (producer or consumer) to discover brokers. When a client connects to one of the brokers (which are already configured as bootstrap servers in the Kafka configuration) it makes a "metadata request". The response includes information about topics, partitions, leader brokers, etc. Once the client gets this info,


![image](https://user-images.githubusercontent.com/69865283/190837553-eafbab0d-99c9-42a3-8680-09c373745859.png)

**Kafka kind of works as both the Queue and Pub/Sub**

* Acts as Queue with the help of Consumer Groups since the msg in one partition of the Topic is execlty consumed by one consumer in that group. If the message is consumed by one consumer of the Group then the same message cannot be consumed by any other consumers in that group. (but we could change the offsets to reconsume the msg)

```
Consumer in a Consumer Group can consume data from any number of partitions but the msgs from one partition can only be consumed by one Consumer in that Consumer group.

Ex:
If we have one Topic with 2 Partitions and 
- If we have 1 Consumer in the Consumer group then the Consumer1 consumes data from both the partitions. (this is kind of equal to normal consumer [we explicity haven't given the conusmer group but Kafka will generate random group id/name ]consuming msg of the Topic from the broker)

- If we have 2 Consumers in the Consumer group then the Consumer1 will consume msg from one partition and Consumer2 consumes msg from other partitons.

- If we have 3 Consumers in that Consumer group then one Consumer (the extra consumer.) will be idle (inactive). can be used for redundancy.

```

* Acts as Pub/Sub (not exactly since brokers won't push data to consumers only the consumers consumes the data) with the single consumer.

> Note: This comparison is kind of relating with those existing models like kafka. 

> In Kafka, every consumers are treated as Consumer Groups. Every consumers will have the group name. Either the group name is provided by us while connecting the consumer with the broker or if not provided then the Broker will generate random group id for that consumer.

**_Kafka produce message once consumed many times (by many consumers)_** the main difference between the Pub/Sub model and the Kafka is that in **_Pub/Sub model the message is pushed to the consumer by the broker where as in Kafka only the consumer reads the message from the Broker_**


![image](https://user-images.githubusercontent.com/69865283/190838409-6bb2a1c9-48df-4802-95bd-4085036b723e.png)



![image](https://user-images.githubusercontent.com/69865283/190838489-b4c9a593-16e6-4e9e-802e-1ec46876d157.png)


![image](https://user-images.githubusercontent.com/69865283/190838768-7e4edcb6-fa7b-43e7-81fd-48a5ce4ac678.png)


![image](https://user-images.githubusercontent.com/69865283/191406254-1d8fba05-6fc4-4264-9af2-a8bc64a7c4ab.png)


![image](https://user-images.githubusercontent.com/69865283/191406287-a44e9e77-24d8-4e99-a883-79470a98da1b.png)


