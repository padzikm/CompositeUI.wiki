### Service separation

System is divided into separate services. Each service has its own data within its own database (or database schema), and can perform operations on this data.
There is no data duplication between services - ie. customer's name is only in one service and no other service knows it.
This results in conclusion that when comes to displaying data to a user, the service itself must render its data, because it's the only one that knows the values that should be displayed.

### Service communication

Services can't have references to each other, so they communicate asynchronously by messaging, for example via queues. When a user wants to perform some action, the command is sent to a specific service, and after handling this command, service publishes an event (or events) saying that some action has just took place in a system.  

After completing handling a command, the only data that can be published is composed of identificators, statuses and dates. Of course data send in a command can contain any information appropriate for a handling service - that is if its service boundaries contain customer's names, then a name can be send in a command, but if customer's names are not included in this service boundaries, than it can't be passed to this service within command.

### UI composition example

![Amazon example](https://www.tigerteam.dk/wp-content/uploads/2015/02/Composite-UI-Amazon.png)