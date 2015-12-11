Examples of different caching strategies you can find in PubSubCache controller

### Widgets

Creating page that is composed of separate widgets can use caching in natural way. Each widget can be cached at different levels

### View models

Caching view models as whole view models with widget id and rendering action is rather pointless, especially because all view models are returned together from each service, in response to incoming request, so you will have to cache all returned view models. When you want to cache view model, it's when it depends on some parameters send in request - because you create view models in response to published request getting data from it, or it renders some static content and doesn't depend on any parameter. In any case, instead of caching whole view model, you can create simple view model and order it to actually call action and not convert it into view name in view model expression tree while rendering view model. As a result given action will be called as child action, where you can pass parameters saved previously, and you can cache all child action as normal action.  
Example of caching view model as child action:  
```csharp
[HttpGet]
[InternalAction]
public ActionResult CustomerSummary(Guid customerId)
{
   var viewModel("widgetId", page => page.Html.Action("CustomerSummary", new ( id = customerId });
   viewModel.RenderAction = true;
   // other actions
   return ViewModels(viewModel);
}

[OutputCache]
[ChildActionOnly]
public ActionResult CustomerSummary(Guid id)
{
    var customer = _databaase.Load<Customer>(id);
    return View(customer);
}
```

### Pages

You can always cache whole pages, or data responses as in every web application - for example if whole your page depends on some public data, you can include this data in main app action method parameter - even if you don't use it - so you will cache data according to this parameter as you planned.  
Example of caching whole response data from main app:  
```csharp
[OutputCache]
public ActionResult CustomerSummary(Guid customerId, string publicValue)
{
   //publicValue is not used but it allows to cache whole response according to this parameter
   //handle request
}
```