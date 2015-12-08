### Service separation

System is divided into separate services. Each service has its own data within its own database (or database schema), and can perform operations on this data.
There is no data duplication between services - ie. customer's name is only in one service and no other service knows it.
This results in conclusion that when comes to displaying data to a user, the service itself must render its data, because it's the only one that knows what values should be displayed.

### UI composition

![Amazon example](https://www.tigerteam.dk/wp-content/uploads/2015/02/Composite-UI-Amazon.png)