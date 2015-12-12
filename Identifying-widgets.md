### Naming widgets

When discussing ui that system should provide to a user, there must be some description of displayed elements, so we know what result of a given request should be. These elements are unique in context of a specific page - they can look the same on different pages and can be described in the same way, but still they are unique in a context of one specific page.  
In a result of identifying page elements we may have a mockup, ui documentation, etc, so when we code code our solution we can for example look at the documentation and know what view should we render.  
So **if we already know what widgets to display and we know their description, we should write down their names, so that we can identify them on a specific page**.  
In this way we have a way to identify view models that are returned from services, because **each widget will be rendered by one specific view model**.  

In project there is UIKeys folder in Web.Common project, where you can find all widgets names in a system. For each controller there is a separate class, within which there are subclasses representing specific action, so you can navigate to components names by page address as controller name and action within controller. There are also folders for each area, where you can again see classes for controllers and subclasses for actions in these controllers, which correspond to page addresses.  

### Widgets format

Elements on a page can look differently according to for example user privilegies. Because widgets are rendered by view models, and we identify these widgets in context of a specific page and not any other conditions, then view model must render themselves in appropriate format. For instace service responsible for a given view model can access user privileges and know to render it in a different style, but this will be transparent to other elements on a page.

### Amount of widgets

You can be worried about amout of widgets on a single page, but looking at [example](https://github.com/padzikm/CompositeUI/wiki/Introduction#ui-composition-example) you can see that widgets are often not a single html element, but a group of elements, which contain some service data and bunch of rather static html.  
The same is for example with forms. You probably don't want to display single input, but rather some labels, descriptions of that input, hidden validation fields, scripts with rules and many more. Moreover forms often can be seen as groups of related conent, so few inputs contain data for one service and other inputs will deliver data to other services, so you can group inputs from one service into one widget and name it appropriately.  

### Widgets and service boundaries

It would be great if all pages would be composed of medium size widgets, that are one to one mapping to a specific service ie single service will have all data needed for specific widget. Of course sometimes it won't be possible to have such clear boundaries for widgets, for instace in tables, or some elements will have multiple small widgets that come from different services, or we may not know exactly yet what will be in some widgets. Solution for this is to define aggregate widget, which won't be different from any other - it will have uniqe name per page and it will be rendered by one view model. Difference is that this view model will for example make ajax call on page load and ask for this widget as if it was separate page, so we can define eg. many small widgets in separate page and not make huge amount of widget within main page, or any elements changes will only affect this separate subsite.  
Change of service boundaries can have impact on displayed widgets - if data needed for displaying element moved fully from one service to another, it's simply change of service that is responsible for delivering this specific view model. On the other hand, if data needed for displaying element moved partially from one service to another, then we can update our widgets names by adding new element with new unique name, or we can let this widget be aggregated view model, that will load via ajax widgets born from partitioning data.

### Widgets and caching

Dividing system into separete services, which deliver data to page greatly increase system's caching capabilities. We can now cache individual components on a page separately, so the way in how we divide a page into widgets can have a lot of influence on building system.  

### Grid for widgets

When we named all widget for a given page, we have all we need to place them in right places and order them to render themselves. We can eventually pass aditional parameters, such as id of container element, that specific view model will be inside, so view model can make ajax request and append its data to specific element.  

In project there is main Web application, where you can find regular mvc view files. Each view is a composition of rendering view models and providing needed global elements, such as form tags.  
Example of grid:  
```html
<h2>header name</h2>
@using (Html.BeginForm())
{
    <input type="hidden" name="testId" value="@ViewBag.Id"/>
    <div>
        //render view model for widget named "firstWidget"
    </div>
    <div>
        //render view model for widget named "secondWidget"
    </div>
    <input type="submit" value="Send"/>
}
```
