Examples of this you can find in PubSubCache controller

Widgets on a page may want to communicate with each other - for example one can change its value when user changes value of other element. When these widgets come from one service, there is no problem, because inside one service, they can know everything about others and for example add event handler to some html elements. However we don't want to let widgets from one service know about other service private widget html ids or names, as this will introduce coupling between services on client side.  
To solve we want to define what events each widget is interested in. After doing this we may find out, that only some of components want to react on some events, so in order to keep loose coupling between services we may introduce publish - subscribe style of communication on client side. If you discover that there are lots of events that each widget wants to subcribe to it may indicate that you may have to rethink service boundaries.  
In this project [PubSub.js](https://github.com/mroderick/PubSubJS) is used for cross-service communication. For each page, each service defines events that it will publish, and data that will be passed to an event, and every other service can subscribe to them without knowing their private data. In this way we can keep services separate from each other and still be able to react on some events going on.  
Example of defining and publishing events when user select products:  
```js
var productsChanged = {
    name: "productsChanged",
    currentIds: [] //list of product ids
};

$("#productsService_products").on("change", function () { //user changes products he wants to buy
                    var list = $(this).val();
                    $.pubsub("publish", productsChanged.name, list);
                });
```
Example of subscribing and handling events for calculating total payment value:  
```js
var productsChangedSubscriber = function (topic, data) {
    if (data == null || data.length === 0) {
        $("#OrdersService_total").text("Total sum: 0");
        return;
    }

    var params = "";
    for (var i = 0, len = data.length; i < len; ++i) {
        params += "productIds=" + data[i];
        if (i < len - 1)
            params += "&";
    }
    $.ajax({
        method: "GET",
        url: "/OrdersService/PubSubCache/GetTotal", //call service directly to calculate total payment value
        data: params,
        success: function (data) {
            var total = data.total;
            $("#OrdersService_total").text("Total sum: " + total); //display total payment value in widget
        }
    });
};

var subscription = $.pubsub('subscribe', productsChanged.name, productsChangedSubscriber);
```