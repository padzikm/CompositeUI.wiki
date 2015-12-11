### Widgets

### View models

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