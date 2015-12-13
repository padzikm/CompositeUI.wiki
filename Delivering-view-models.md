When we defined widgets that will be a specific page, we want to render them. Because for each widget there is responsible one view model, so we have to create view models and deliver it to a grid view.  
Because view models are created by services and grid view accept view models collection, so there must component that are responsible for gathering view models from services and pass them to grid view. As grid view is rendered from main application, which is responsible for handling request, it will be also responsible for collecting view models from services.  

### Publishing request

When request arrives to main application, services want to handle and possibly create view models for specific widgets. Because each widget is unique in context of given page - even if it's the same name on many pages it is unique on every single one - when we have specific page, we have widgets that should be rendered. As a result we have to find some kind of mapping between requested page and service action, so that each service knows what widgets is asked for. However this kind of mapping alread exists - it is routing, that maps incoming request into action that should handle it. So we woud like to to use routing mechanism for letting services know to create view models, instead of calling them directly.  
If we could use routing, that will mean that will publish incoming request to all services, so that they can handle it in their way - we won't need to define any interface for calling services directly and mapping request on action.  
Example of IRequestHandler that every service provides to publish request to it:
```csharp
public interface IRequestHandler
    {
        Task HandleRequest();

        Task HandleRequest(Dictionary<string,object> parameters);

        Task HandleRequest(IEnumerable<string> uiKeys);

        Task HandleRequest(IEnumerable<string> uiKeys, Dictionary<string,object> parameters);
        
        Task<IEnumerable<IViewModel>> GenerateViewModels(IEnumerable<string> uiKeys);

        Task<IEnumerable<IViewModel>> GenerateViewModels(IEnumerable<string> uiKeys, Dictionary<string, object> parameters);

        Task<IEnumerable<IViewModel>> GenerateViewModelsOnInvalidModelState(IEnumerable<string> uiKeys);

        Task<IEnumerable<IViewModel>> GenerateViewModelsOnInvalidModelState(IEnumerable<string> uiKeys, Dictionary<string,object> parameters);
    }
```
There are two kinds of request handling - simply handling request on post action, and afterwards main application redirects user to different page according to post - redirect - get pattern, and delivering view models on get request.  

### Internal routing

Because routing is web application is one, that gets us to main application's actions, we have to define internal routing for each service. We can make an exact copy of global routing, so that when request arrives and it is published to all services, each service will get data from static HttpContext and get a route that points to service specific action. This can be achieved by changing route's namespace, because when mvc infrastructure creates controller for given route, it looks for one in given route's namespaces. So when we change namespace in each route in copy of global routing to one that points to service specific namespace, mvc infrastructure will look for controller for the same name as in main application and action the same as in main application, but in different namespace. Furthermore because widget's look can depend on parameters send in request, we want to pass this parameters to each service. However this will be done automatically, because this data is already included in static HttpContext, so for each route for each service this data will be available, as all service are integrated into one process.  
As a result for each service there is created its own copy of global routing with customized namespace pointing to service namespace and when matching route is found, mvc handler is invoked to create and invoke specific action in specific controller. In effect service handler for given request will be action method, that is named the same as main application's action in controller that is named the same as main application's controller and optionally in area that is named the same as main application's area. In this way we can define service request handlers that are loosely coupled with main application and are logically consistent with incoming request.  
Example of handling request:  
```csharp
namespace MainApplicationNamespace
{
    public class SomeController : WebController
    {
        public ActionResult SomePage(some_parameters) //main app's action for handling request
        {
             //publishing request to services
        }
    }
}

namespace ServiceApplicationNamespace
{
    public class SomeController : ServiceController
    {
        public ActionResult SomePage(some_parameters) //main app's action for handling request
        {
             //publishing request to services
        }
    }
}
```

### Data in view models

### Gathering view models