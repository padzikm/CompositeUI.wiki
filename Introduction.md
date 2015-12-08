### Service separation

System is divided into separate services. Each service has its own data within its own database (or database schema), and can perform operations on this data.
There is no data duplication between services - ie. customer's name is only in one service and no other service knows it.
This results in conclusion that when comes to displaying data to a user, the service itself must render its data, because it's the only one that knows the values that should be displayed.

### Service communication

Services can't have references to each other, so they communicate asynchronously by messaging, for example via queues. When a user wants to perform some action, the command is sent to a specific service, and after handling this command, service publishes an event (or events) saying that some action has just took place in a system. After completing handling a command, the only data that can be published is composed of identificators, statuses and dates, so for example when a customer adds items to a shopping chart, an event class can look like:
`public class ProductsAdded : IEvent
{
    public Guid CustomerId { get; set; }
    public IEnumerable<Guid> ProductsIds { get; set; }
}

### UI composition example

![Amazon example](https://www.tigerteam.dk/wp-content/uploads/2015/02/Composite-UI-Amazon.png)