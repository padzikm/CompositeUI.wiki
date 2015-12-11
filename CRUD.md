Example of this you can find in ProducDrafts controller

### Service private data

Sometimes you don't want to create commands to handle them inside system asynchronously, but rather want to enable users simple crud and give them response immediately. There is one rule you must remember - you can do crud only with data from only one service and for data that hasn't been published yet to other services - this is private service data. If you break this rule and allow to modify public service data without publishing this change to others, system may end up in inconsistent state. For example if you want to delete resource that has been already published, you can't do it without nottifying other services, because other service will have resourceId of a resource that no longer exists, or even worse - it will have resourceId, that will point to newly created other resource after deletion previous one. The same is for editing resources.    

### Create

Handling creating request is like handling any other requests, with restriction that only one service, the one which data is created, can handle request. So when post request comes, it can be only one service that will respond to it. This isn't validated by infrastructure, but if you don't want other service to accidently handle private in some way, you sould validate this by yourself.  

### Update

### Delete

Deleting resource is just like creating one - nothing unusual and only remember that only one service can handle this request.

### Preview