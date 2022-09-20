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

> kafka-server-start with its properties file,

![image](https://user-images.githubusercontent.com/69865283/190544510-5f0285fc-634f-4e71-baa5-b5f10602ffb3.png)


Kafka server port (by default)

![image](https://user-images.githubusercontent.com/69865283/190544777-78ca08ad-3cfb-4619-b0ab-8a8d4d463f97.png)


**_Optionally we could change the logs dir for the Zookeeper and Kafka Server (Broker) in the respective properties files_**

![image](https://user-images.githubusercontent.com/69865283/190545295-28e361a5-cb39-4f74-9767-5e3832085f62.png)

Edit the properties files with the path you desired and then start the Zookeeper and the kafka server using tha properties files.

(We can start as many Kafka Servers(Brokers/Kafka Nodes) we want in the Kafka Cluster)

> A Kafka cluster is made up of multiple Kafka Brokers. Each Kafka Broker has a unique ID (number). Kafka Brokers contain topic log partitions. Connecting to one broker bootstraps a client to the entire Kafka cluster. For failover, you want to start with at least three to five brokers. A Kafka cluster can have, 10, 100, or 1,000 brokers in a cluster if needed.

**Now we are ready to use  the kafka**

Connect to the broker and list the topics. As of now there is no topics

```kafka-topics.sh --bootstrap-server localhost:9092 --list```

![image](https://user-images.githubusercontent.com/69865283/190546915-d47fa416-d9ac-4435-a5b4-40fc419223f8.png)


**Create topic**

```kafka-topics.sh --bootstrap-server localhost:9092 --topic first_topic --create```

![image](https://user-images.githubusercontent.com/69865283/190547304-7cb38cc4-7871-466b-bc11-24ad61d046fc.png)

**Describe the topic**

```kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic first_topic```

![image](https://user-images.githubusercontent.com/69865283/190547491-90a9b0c1-8b9a-47ec-8a69-245f38418a56.png)

we could see that PartitionCount: 1  and ReplicationFactor: 1 (by default since we haven't specified them while creating the topic.). 

Partition: 0 (Partition id starts from 0,..) We have only one partition for that topic so that topic is the leader. Leader: 0

Also, we could give our own values while creating the topic.

Now lets quickly produce and consume on this topic

**Producer and Consumer**

Producer : ```kafka-console-producer.sh --bootstrap-server localhost:9092 --topic first_topic```

Consumer : ```kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic first_topic --from-beginning```

![image](https://user-images.githubusercontent.com/69865283/190548353-8dbad942-40d4-47aa-b562-ef7e1203ed59.png)


**_Creating topic with custom partitions and replication factor_**

> Note: **--replication-factor** should be less than or equal to number of Kafka Brokers (Server) in a cluster

![image](https://user-images.githubusercontent.com/69865283/190661769-e3a0afe6-880b-48aa-a079-303e0a58a7e8.png)

* **Leader: 0** means the broker with the ID 0 is the leader.

* **Replicas: 0** means the broker with the ID 0 is a replica.

* **Isr: 0** means the broker with the ID 9 is an in-sync replica.

Some more example

```
Topic: third_topic	TopicId: 84yqCErzTG27J4wv44dkPQ	PartitionCount: 4	ReplicationFactor: 3	Configs: cleanup.policy=delete
Topic: third_topic	Partition: 0	Leader: 2	Replicas: 2,3,1	Isr: 2,3,1
Topic: third_topic	Partition: 1	Leader: 3	Replicas: 3,1,2	Isr: 3,1,2
Topic: third_topic	Partition: 2	Leader: 1	Replicas: 1,2,3	Isr: 1,2,3
Topic: third_topic	Partition: 3	Leader: 2	Replicas: 2,1,3	Isr: 2,1,3
```
![image](https://user-images.githubusercontent.com/69865283/190663200-5cac2d67-3db5-4284-984b-0303faaa8f70.png)


To increase the number of partitions in a Kafka topic, Use the kafka-topics.sh CLI with the --alter option

![image](https://user-images.githubusercontent.com/69865283/190664707-be39e604-df5b-425e-a873-5943cb6b2fe6.png)


```kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic first_topic --partitions 5```

Here are the common mistakes and caveats with the **kafka-topics.sh --alter** command:

This command is NOT RECOMMENDED to run when your consumers are relying on **key-based ordering as changing the number of partitions changes the key-hashing technique**

* _You can only add partitions, not remove partitions_

To delete a Kafka topic, Use the kafka-topics.sh CLI with the --delete option

```kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic first_topic```

![image](https://user-images.githubusercontent.com/69865283/190666155-38b8e6a5-cc4f-4b76-a50f-b6571b9cfd9b.png)

**_More on Producer_**

![image](https://user-images.githubusercontent.com/69865283/190666934-0d35f636-10a1-4ebf-9687-4b5eceec455a.png)

![image](https://user-images.githubusercontent.com/69865283/190667081-bfef0926-1a8b-48ff-9241-6bf0c3e62708.png)

![image](https://user-images.githubusercontent.com/69865283/190667145-a312b49c-4bdf-44b2-8bbe-8722076e8e08.png)

![image](https://user-images.githubusercontent.com/69865283/190668351-f30627b4-2dae-46fe-9d58-457ee49bc0ac.png)

**_More on Consumer_**

```kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic first_topic```

If you need to read historical data, using the ```--from-beginning``` option. Otherwise, you will only be reading future data

**By default, the Kafka Console Consumer does not show the key, or any partition information.**

![image](https://user-images.githubusercontent.com/69865283/190669301-d51d431e-15e9-4c76-b26f-b1999c0fe6c9.png)

![image](https://user-images.githubusercontent.com/69865283/190671524-c183b3e5-423c-4bac-9342-179af58a4b17.png)

```
kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic first_topic --formatter kafka.tools.DefaultMessageFormatter --property print.timestamp=true --property print.key=true --property print.value=true --from-beginning
```

![image](https://user-images.githubusercontent.com/69865283/190672121-d9d2443c-aa3d-457f-959e-25c0545e6afc.png)

![image](https://user-images.githubusercontent.com/69865283/190672722-79e159c5-61c4-496a-910f-d40223a582cc.png)

More properties are available such as:

* print.partition

* print.offset

* print.headers

* key.separator

* line.separator

* headers.separator

_**How to create consumers in a Kafka Consumer Group?**_

* Create a first kafka-console-consumer and assign a group name with **--group**

![image](https://user-images.githubusercontent.com/69865283/190674319-b40bad92-b261-46d6-8f47-79220b9fdd57.png)

![image](https://user-images.githubusercontent.com/69865283/190674375-feb5abb6-6234-406f-a0d4-e1200459f8c4.png)

![image](https://user-images.githubusercontent.com/69865283/190676442-4b680be3-e550-49d2-bc88-7c0833c09578.png)


**_List Consumer groups_**

![image](https://user-images.githubusercontent.com/69865283/190678531-cb4abb60-2562-4850-8e64-a866c143fc60.png)

![image](https://user-images.githubusercontent.com/69865283/190678938-743bf8f9-3777-4882-a050-5d87afeb9faa.png)

In the above image you could see the random consumer id for the consumer.

**_In Kafka every consumer is considered as the Consumer group. The Diff is if we provide the --group name then it will be in that group else kafka will assign random group id_**

Describing the group **cg1** which i have created eariler

![image](https://user-images.githubusercontent.com/69865283/190680032-37f30902-b1cc-44bb-b4ea-322bd96d2224.png)


**_To Reset the Offsets_**

* To reset the offsets for the particular topic of the particular group

```kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group consumer-grp-1 --reset-offsets --to-earliest --execute --topic first_topic```

* To reset the offsets for the all the topics of the particular group

```kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group consumer-grp-1 --reset-offsets --to-earliest --execute --all-topics```

> Note: Assignments can only be reset if the group is inactive

![image](https://user-images.githubusercontent.com/69865283/190681590-e4209399-f41d-4b36-a812-f414ffa2fede.png)

--to-earliest makes that the consumers in the group not yet readed any msg.

We could see that in the **LOG-END-OFFSET** and **LAG**

To prove that let me open one consumer in that consumer group

![image](https://user-images.githubusercontent.com/69865283/190682153-90e5ac12-d968-4ae1-aa67-1c43c63caed5.png)

I have received all the msgs from the begining since the offset is set to earliest. Let me now check the offset

![image](https://user-images.githubusercontent.com/69865283/190682333-c892160d-5985-40e3-a30d-7d1e02eff0f2.png)

LAG is 0 (all the messages were read by that group)


![image](https://user-images.githubusercontent.com/69865283/190682706-6d315da9-206f-4c9f-ab92-1b6dbfbeebc2.png)


> * If you consume in a consumer groups using the --group command, then if you try using the --from-beginning option afterwards with the same group, it will be ignored. Instead, you need to reset your consumer groups as [shown here](https://www.conduktor.io/kafka/kafka-consumer-group-management-cli-tutorial).

> * If you don't specify a --group option, the consumer group of the consumer will be a random consumer group such as console-consumer-11984

> * If you see one consumer getting all the messages, that probably means that your topic was only created with 1 partition, which you can verify with the kafka-topics --describe command


**How to list all Kafka consumers in a consumer groups using the CLI?**

```kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group <grp_name>```

![image](https://user-images.githubusercontent.com/69865283/190683646-af87ebb3-317a-49cf-9300-cc46267f31df.png)


**Listing consumer groups state**

```kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list --state```

![image](https://user-images.githubusercontent.com/69865283/190683796-32585de3-a812-4a4c-804d-2ced27adc096.png)

**Describe all consumer groups and state**

```kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --all-groups  --state```

![image](https://user-images.githubusercontent.com/69865283/190684102-b9e18add-efed-4e2f-984a-b70d0e432f03.png)


**_How to delete a consumer group in Kafka_**

```kafka-consumer-groups.sh --bootstrap-server localhost:9092 --delete --group <grp_name>```

**_if you want to only delete offsets for a specific topic_**

```kafka-consumer-groups.sh --bootstrap-server localhost:9092 --delete-offsets --group <grp_name> --topic first_topic```

### Without Zookeeper

[Doc](https://www.conduktor.io/kafka/kafka-kraft-mode)

