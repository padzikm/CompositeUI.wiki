In some cases one request can be handled by multiple services - for example when creating resource that has data that belongs to many services and we want to either successfully create whole resource, or not create it at all, so we want to span multiple services in one transaction. Because all services are integrated into one process, we can naturally enlist their actions into one transaction. As a result when all services handle their actions successfully, transaction is commited and when any service fails and throws an exception, transaction will be rollback.  

### One transaction

You can see transactions in action by starting CustomersService.Service project, which will wait for messages in its queue and navigate to /Test/AddCustomer page. On this page you will have form for creating customer, that has data from two services - age from OrdersService and name and surname from CustomersService. CustomersService's handling logic of this request is just pack its data into command and send it to CustomersService.Service queue, where when data arrives it will be displayed. OrdersService on the other hand will just validate sended customer's age and if it's less or equal to zero it will throw an exception, or returns success otherwise. Main application simply enlists all service handling in one transaction.  
Example handling logic in CustomersService:  
```csharp
[HttpPost]
[InternalAction]
public ActionResult AddCustomer(Guid testId, [Bind(Prefix = CustomersConsts.RouteServiceValue)] TestModel model)
{
      var cmd = new CreateCustomer()
      {
           Id = testId,
           Name = model.Name,
           Surname = model.Surname
     };
    _bus.Send(cmd);
    return RequestHandled();
}
```
Example handling logic in OrdersService:  
```csharp
[HttpPost]
[InternalAction]
public ActionResult AddCustomer(Guid testId, [Bind(Prefix = OrdersConsts.RouteServiceValue)] TestModel model)
{
       if (!ModelState.IsValid)
           throw new InvalidOperationException();
       return RequestHandled();
}
```
Example handling logic in main application:  
```csharp
[HttpPost]
public async Task<ActionResult> AddCustomer(Guid testId)
{
       return await HandleRequestInTransaction(() => RedirectToAction("Summary", new { id = testId }), () => RedirectToAction("AddCustomer"));
}
```
You can enter different values of age and see that if every service completes successfully, command arrives to customers service queue and if age is not valid in orders service, exception is thrown and error is displayed and there is no message sent to queue.   

### Multiple transactions

You can also want to enlist only some service actions in transaction and other actions not, or in different transaction. For example when we can have form that have some relevant data, ie customer data and some statistic data ie how does user know about our page from - we want to create customer in transaction, but statistic data is not so important to rollback whole customer creation when for example its database goes down. In order to that we must pass some parameter to services,  that will say what parts of form we wish to handle now. For this purpose we can use widget names, as each form is composed of widgets. In this way these widget keys that we passed will be available for services and they can check which part of the form should they handled if they provided multiple widgets, or if they should handled at all if they provided only one widget. It's important to note that we can only ask services to respect main app's request, as we publishing request and invoking service actions directly, so checking widget names can be error prone. If you need this type of behaviour in many places, then you can for example add javascript onsubmit event handler and when user submits form send two separate request that will be handled separately in its own transactions without necessity of checking widget names.  
Example of sending two requests from one form for two separate transactions:  
```js
<form method="POST">
    <div id="customersData">
        //render view models responsible for customer data widgets
    </div>
    <div id="statisticsData">
        //render view models responsible for statistic data widgets
    </div>
</form>
<script type="text/javascript">
   $(function(){
       $("form").submit(function(e){
           $("#customersData input").prop("disabled", true); //optionally disable customers inputs so that form sends ony statistic data
           $.ajax({
              method: "POST",
              url: "/StatisticController/AddCustomer",
              data: $(this).serialize()
           });
           $("#customersData input").prop("disabled", false); //enable customers inputs so that form sends them if previously disabled
           $("#statisticsData input").prop("disabled", true); //optionally disable statistic inputs so that form sends ony customers data

       });
   });
</script>
```

### Transaction performance

There is also question about transaction performance, because in this approach transactions will be distributed from definition.