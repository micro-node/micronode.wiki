# Microservice

There are lots of writings and definitions out there about what should a Microservice be, what boundaries it should have and how it should be wired to other Microservices. Micronode tries to take a more optionable view on the subject. We just provide you with some guidelines to take you up and running in no time. You are free to model this system to you likings.

The simplest Microservice is some set of functionality remotely accessible with an api through some communication protocol.

Micronode relies heavily on [ØMQ](http://zeromq.org/) as a communication layer. As such Microservice should expose their functionality through use a [[ØMQ asynchronous reply socket]].

To be full compatible with the Micronode system the calls to the service should follow this unified RPC style manner that has this form [ method, arguments, context ]:

- method: the name of the method you want to call remotely
- arguments: a list of arguments needed for the call
- context: some context information you want to pass along like session data


Some more advanced Microservices need to emit and react to events in the system. These events should be passed in and out through pub/sub ØMQ sockets. 

It's important to notice that all the Micronode internal services follow exactly the same principles and rely also on events to gather information.   

To be fully Manageable, a Microservice should also expose lifecycle methods like: 
- start
- stop
- fork
- connect
- disconnect

To be supervisable a Microservice should emit events about it's doings and metrics.




 