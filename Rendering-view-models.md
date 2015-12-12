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

### Executing view model



### External routing 

### Finding physical view files

### Template views