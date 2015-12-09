Public api can change even if we plan it very carefully, so there may be few concerns about it.  
First, you may have created your service api, that for instance is called with ajax from javascript component and now new public api will duplicate its signature. There is simple solution to this - use attribute, that will allow decorated actions to respond only to public (internal) api and another attribute for reacting on service (external) api. In project these attributes are named InternalActionAttribute and ServiceActionAttribute respectively. Of course compiler must agree too, so you may have to add some nullable parametr to action if they have the same signature - ie object o parameter.  
```csharp
[HttpGet]
[InternalAction]
public ActionResult PublicApi()
{
    //It will be fired only when request is made to main application and it's published internally to services web applications
    return View();
}

[HttpGet]
[ServiceAction]
public ActionResult PublicApi()
{
    //It will be fired only when request is made from outside to specific service, or as ChildAction eg for rendering view model
    return View();
}

[ServiceAction]
[ChildActionOnly]
public ActionResult PublicApi(object o)
{
    //It will be fired only when request is made as ChildAction eg for rendering view model, nullable not relevant parameter for compiler agreement
    return View();
}
```