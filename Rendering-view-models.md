After all services return view models for given page it's time to display their content. Because most probably each view model wants to invoke specific view, or action we have to able to route to this specific content, as these actions will be invoked from main application context. Furthermore in these views it's likely that we will want to execute other service specific actions, or template views.  
In order to tell view model to render itself, we pass it current page, so view model can invoke some action, and optionally id of container html element, so that rendered widget could for example append its content after making ajax call.  
Part of IViewModel class responsible for rendering view model:  
```csharp
public interface IViewModel
{
    MvcHtmlString Execute(WebViewPage viewPage);
    MvcHtmlString Execute(WebViewPage viewPage, string containerId);
}
```

### External routing 

Most probably view model will want to execute some service specific view, or action, so when this call will be executed, main application routing will search for route that will show what should be invoked. As a result, in order to execute service view, or action, each service has to register itself in main application's routing. Because each service is developed independently, there can be multiple routes that match the same view or action request, so each service must register itself in unique way.  
To solve this, we register each service in main application routing with unique key - for example service name, as it is unique in whole system. In this way in global app's routing there will be multiple routes that can handle the same route, but each of them will fire only when specific key will match their own key.  
Example of registering service routing with service key:  
```csharp
public class TestAreaAreaRegistration : ServiceAreaRegistration
    {
        public override string AreaName 
        {
            get 
            {
                return "TestArea";
            }
        }

        public override void RegisterArea(AreaRegistrationContext context) 
        {
            CreateRoute( //creates custom route that will fire only when service key is passed
                context,
                CustomersConsts.ServiceName + "_TestArea_default",
                CustomersConsts.ServiceName + "/TestArea/{controller}/{action}/{id}",
                new { action = "Index", id = UrlParameter.Optional }
            );
        }

        protected override string RouteServiceValue //service specific key
        {
            get { return CustomersConsts.RouteServiceValue; }
        }
    }
```

### Finding physical view files

### Template views