# Supervisor

The Supervisor ist an essential piece of Micronode. It enables Developers with the right tools to debug and gather metrics about their microservices and the way they interact with each other. The Supervisor is able to achieve that thanks to all the events the Services trigger. 

When the system starts one instance of the Supervisor Service will be automatically instantiated. You can configure the location as always in `package.json` at the service level like this:

    {
      "micronode": {
        "supervisor": "URL",
        ....

As long as you have the right credentials to access the URL. An instance will be deployed there, if there is none, and all metrics about the activity of the service will be stored there. To make you life easy we provide you an interface where you can see the whole activity of the System in realtime. 

As we already discussed, we take security very seriously. the supervisor interface will be launched only locally an communicate over ssl with the supervisor.

To manually launch a supervisor just use the cli command `micronode supervisor start`.

Supervisor data could be persisted in various Databases. Per default we will use mongodb. But if you feel the need to change that, just extend the configuration with 

    {
      "micronode": {
        "supervisor": {
          "url": URL,
          "database": {
            "type": "mysql",
            "creadentials": credential_file 
          }
       ...

The credential file is just a private JSON file with your username and password

    {
      "username": USERNAME,
      "password": PASSWORD
    }