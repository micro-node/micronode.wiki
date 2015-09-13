# Service Registry

The Service Registry is a place where you can register your services. Micronode provides a free public one under www.micronode.com/registry but you can choose to host your own. To do that just provide the Micronode System with the address of a machine you control (over ssh or local). In the Node.js world when creating a service just extend your `package.json` with 

    {
      "micronode": {
        "key": "private-key.pem",
        "cert": "public-cert.pem",
        "registry": "IP" // of the machine where the registry should be
      }
    }

This will create a Registry Service at the remote machine if it doesnt find one.

If you would like to start one manually yourself, you could easily do that using our cli with the command `micronode registry start`