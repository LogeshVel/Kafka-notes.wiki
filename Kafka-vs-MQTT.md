**MQTT**

Push based model. The Broker will push the message to the machine that subscribed to that topic once it is connected to the Broker.

This push is made possible via standing TCP connections. MQTT uses TCP. Due to ordering requirements MQTT over UDP is not possible.

One of the benefits of MQTT is that it does not need to poll in order to receive messages.

**Kafka**

Pull based model. The machine will poll for the message once connected. Also Kafka is distributed streaming platform


![image](https://user-images.githubusercontent.com/69865283/191405337-b3c88d13-d6e0-41bc-8c60-970dba9b1c9a.png)

![image](https://user-images.githubusercontent.com/69865283/191405392-843e3f42-8839-4775-8f74-df4366465ffb.png)


**_Kafka focuses on the storage and reading of data, aiming at streaming data processing scenarios with high real-time performance, while MQTT broker focuses on communication between client and server._**


![image](https://user-images.githubusercontent.com/69865283/191405722-f93ec825-49c9-4fc8-8e77-4ef5d831ce4c.png)


