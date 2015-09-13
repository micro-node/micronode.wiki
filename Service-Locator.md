# Service Locator

The service Locator is another important aspect of the Micronode System. Apart from it's important role of finding services registered in the [[Service Registry]] it is also responsible of instantiating the clients that know how to talk to these services. In the Node.js world it just extends the Module Loading System so that a simple `require` can load a remote Micronode Service. The Service Locator creates then a  client that looks exactly the same as a normally required package. This eliminates all the difficulties related to transforming Monolith like System into a fully managed set of Microservices. 
As a developer you could choose to deploy some of you modules into microservice with the [[Service Launcher]]. These Modules will be automatically registered in the [[Service Registry]] and available to you app as a simple `require`.

Now you really should think hard about the architecture of your System and create services that makes sense. We believe that with the right type of abstraction comes the most benefits. With Micronode we try to provide just enough powerful tools, to enable you to create the most complex architectures possible.

We also offer an eco-system that enables you to try and share Microservices with our public [[Service Registry]]. It's like NPM for Microservices. 