A Micronode Service is nothing more that an instance that consumes and produces messages. To be fault robust and scalable we use The AMPQ messaging protocol and more precisely RabbitMQ. So to integrate you service into Micronode you just need to start an instance of RabbitMQ and start consuming and sending  messages in a standardized way through a local Queue. 

In Micronode we defined the following specs:

- The AMPQ Queue should have the name "micronode-messages"
- All Notification messages are json messages
- All RPC calls to the Service are json messages that adheres to the json-rpc 2.0 spec
- 