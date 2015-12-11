Public api can change even if we plan it very carefully, so there may be few concerns about it.  
First, you may have created your service api, that for instance is called with ajax from javascript component and now new public api will duplicate its signature. There is simple solution to this - use attribute, that will allow decorated actions to respond only to public (internal) api and another attribute for reacting on service (external) api. In project these attributes are named InternalActionAttribute and ServiceActionAttribute respectively. Of course compiler must agree too, so you may have to add some nullable parametr to action if they have the same signature - ie object o parameter.  
```csharp
[HttpGet]
[InternalAction]
public ActionResult PublicApi()
{
    //Fire only when request is made to main application and it's published internally to services web applications
    return ViewModel("widgetId", someAction);
}

[HttpGet]
[ServiceAction]
public ActionResult PublicApi()
{
    //Fire only when request is made from outside to specific service, or as ChildAction eg for rendering view model
    return View();
}

[ServiceAction]
[ChildActionOnly]
public ActionResult PublicApi(object o)
{
    //Fire only when request is made as ChildAction eg for rendering view model, nullable not relevant parameter for compiler agreement
    return View();
}
```  

Another concern is about correspondence between public api and service reactive api - they must be exactly the same to automatically fire for a given request. This is more aspect of your perspective than a technical thing. Technically if public api changes, you will create its new counterpart in a given servie web application and you may just invoke abstracted dependency inside your service, no matter what action from, or it can be action that is called for multiple requests because it provides widget that is common to many pages. In this case there is no problem, because changing public api won't affect service action that is already used in many places, as it isn't specific to one concrete page.  
It can also be that your service doesn't have many repetitive responses and on almost every request it provides uniqe response, so its not so abstracted away. It is then more generall question how do you react on these situations in any project - when you have specific api for a given page that's address is logically consistent with main page's address, so you don't have to wonder each time what this call does, and suddenly main page's address changes - do you also change other api's address to remain logically consistent, do you create new action in referred api that calls old action, or do you leave old action and use as it is forgetting about logical consistency. In any case you can do it here - either you can move service action for example from one controller to another to remain fully consistent with main api, or you can create new simple corresponded service api that will for example call other action in possibly other controller, or return view model that will call original service api.  
```csharp
[InternalAction]
public ActionResult NewPublicApi()
{
    //some abstracted component wil return needed data, no matter where it will be called from and we move all views for view models from old api location to this new one
    var someModel = _someDependency.CreateModel();
    return ViewModel("widgetId", page => page.Html.Action("NewPublicApi", new { model = someModel });
}

[InternalAction]
public ActionResult NewPublicApi()
{
    //gather data needed for request and call previous api to render it without moving views
    var someModel = _someDependency.CreateModel();
    return ViewModel("widgetId", page => page.Html.Action("OldAction", "OldController", new { area = "OldArea", model = someModel });
}

[InternalAction]
public ActionResult NewPublicApi()
{
    //do not gather any data and only return view models with required names that will call specific old actions and old action will return view, not view models
    var viewModel = new ViewModel("widgetId", page => page.Html.Action("OldAction", "OldController", new { area = "OldArea" });
    viewModel.ReturnAction = true;
    return ViewModel(viewModel);
}
```

Other question is how often does your public api change? You probably start with most important subdomains and you want to make their public api as stable as possible, because next public elements and operations can naturally rely on them. Changing api probably will bite you in any system built in any approach, so it's not as much a technical issue, because it can be solved, as it is about your approach to this subject in general.