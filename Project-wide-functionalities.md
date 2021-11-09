# MQTT

To enable communication between multiple devices we make use of the MQTT protocol. The MQTT protocol is a lightweight communication protocol based on TCP but can be implemented on many forms of data transportation.<br>
Our MQTT client is based on 2 Javascript files:
-	scripts/browserMqtt.js
-	scripts/mqtt_client.js

browserMqtt.js is the library that allows us to create websocket MQTT connections. In mqtt_client.js we initialize our MQTT client and connect to the MQTT broker. This file also defines some functions that add some helpful abilities to the client.
The client connects with the following MQTT broker: <br><br>
host: wss://broker.emqx.io<br>
port: 8084 <br><br>
For the user the following methods are available:<br>
```Client.subscribe(<<topic>>)```<br>
This function allows the user to subscribe to a specified topic wich will notify the broker that the user wants to receive messages send to that topic
<br>```Client.publish(<<topic>>, <<message>>)```
	<br>This function allows the user to publish messages to a specified topic. 
<br>```mqtt_add_topic_callback(<<topic>>, callback(<<topic>>, <<message>>)```
	<br>This function allows the user to add a callback function to a topic. If a message is received all callbacks linked to this topic will be executed.
<br><br>
The MQTT client uses a TLS connection because browsers do not allow to connect to a non-secure connection over a HTTPS connection. This is also why we use a public broker. It is possible to create a local broker that uses SSL/TLS. But it makes use of self-signed certificates and some browsers do not accept TLS/SSL WebSocket connections to servers that use self-signed certificates.
