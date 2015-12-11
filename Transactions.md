In some cases one request can be handled by multiple services - for example when creating resource that has data that belongs to many services and we want to either successfully create whole resource, or not create it at all, so we want to span multiple services in one transaction. Because all services are integrated into one process, we can naturally enlist their actions into one transaction. As a result when all services handle their actions successfully, transaction is commited and when any service fails and throws an exception, transaction will be rollback.  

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