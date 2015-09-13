# Service Launcher

The Service Launcher is one of the most important concepts in Micronode. The Service Launcher has only one mission: launch a Microservice that follows the principles defined in [[Microservice]].

It works as follow:

Code -(goes in)-> Service Launcher -(goes out)-> Fully manageable and supervisable Micronode Microservice.

How Code get's transformed to a Microservice is really a design choice of the developer of the Service Launcher. We believes that the best Service Launcher are those who hides as much internals details as possible. Code launched by the Launcher should look idiomatic to the Language it's written on and only defines the set of functionality without worrying much about the communication layer of the Microservices.

In Node.js words a Service launched by the Service launcher could look like this:

    module.exports: {
    
      method1: function(arg, cb){
        
      },
      method2: function(arg, cb){
        
      }
    }

The important thing to note here is that this Code could be run and tested locally without any Micronode intervention. But not all services are this simple. Some Services need access to others and emits and reacts to events. For this purpose we created a the NPM Package `micronode`. For example:

    let μnode = require('micronode'); // import the micronode system and monkey patch require
    let service1 = require('registry/service1'); // this require is different as it load a remote microservice
    let service2 = require('registry/service2'); // the Service Locator finds registered remote services

    μnode.emit('some_event', {some: 'data'}); // services can emit events to the whole system
    μnode.on('interesting_event', function(data){...}); // services can subscribe to interesting events

    service1.emit('hello', {some: 'data'}); // you can also emit events directly to a specific service 

    module.exports = {
      
      getD1D2: function(callback){
             
        service1.method(function(err, d1){
          
          if(err) return callback(err); 
          
          service2.method(function(err, d2){
            
            if(err) return callback(err);

            callback(null, {d1 ,d2});
          })
        })
      }
    }

As you can see this takes dealing with Microservices to whole new level of simplicity. It's almost intuitive to use and write microservices. We believe that with this kind of approach we will make writing microservices and sharing them with others a child's play. To be able to finds remote Services the Micronode System uses the [[Service Locator]] to communicate with another important piece of the System: the [[Service Registry]].

Am important question at this stage might be: But how does Services get registered into the [[Service Registry]]?

Well we decided to put all [[configuration|Configuration Format]] data related to Micronode in the `package.json` file under the property `micronode` like this:

    {
      "name": "service1",
      "version": "1.0.0",
      "main": "index.js",
      "micronode": {
        "registry": "www.micronode.com/registry" // this is the public registry provided by us
      }
    }

The same registry address is used to register and find this Services.
If you need more fine grained control over where services are registered just extend the registry property with more namespaces like this:

    {
      "micronode": {
        "registry": {
           "default": URL, // this where this service will go
           "one": URL, // these are used by the service locator to find other services
           "tow ": URL // another namespace
        }
      }
    }

This kind of configuration enables a more complex scenarios. To access those namespaces just

    let service1 = require('one/service'); // this loads a service from the namespace one
  
At Micronode we take security seriously as such if provided with a set of ssl keys we will automatically encrypt all communication between the services. 

    {
      "micronode": {
        "key": "private-key.pem",
        "cert": "public-cert.pem"
      }
    }  


Services are launched automatically by the Micronode system as soon as they are required. If you need to manually launch one just use the cli command 'micronode .' in the project folder. This will automatically choose the right launcher for the job, launch the service and register it. 

We wrote a Service Launcher for Node.js Microservices. Feel free to dig into the code to see how such a Launcher might look like.