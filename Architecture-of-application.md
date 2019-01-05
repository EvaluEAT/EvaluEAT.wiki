This is a microsystem architectured application, the exact architecture can be seen on the following image:

![architecture model](https://github.com/EvaluEAT/EvaluEATenvironment/blob/master/doc/evalueat_architecture.png)

Currently there is one core service ("backend") but it should not be accessed directly (actually the service can be requested on port 8081). The application can be accessed through the gateway service. Its responsibility is the user authentication, the serving of the angular client application and the passing of users requests to the core where the data and the business logic "stored".

These services are completely stateless, which means that multiple instances can be started at the same time, and any of them should be able to handle any requests. The JHipster Registry is responsible for registering the started services, and start new instances if the existing ones are overloaded.

The core and the gateway are connected to separate databases, they are using the MySQL - fork **MariaDB**. Each of these services are running separately in docker containers, which are basically virtual machines with virtual network. This internal network can be accessed only through the published ports which are currently 8080 (for gateway) and 8761 (for registry GUI)

Currently the application can be accessed only from a browser, but with [electron.js](https://electronjs.org/) it will be easy to convert it to a mobile or desktop application.