Thera are two standard way of scalling - scalling up, where we deploy our system into better hardware, or scalling out, where we add more machines to work in parallel. With this solution there is also third way in a natural way.  

**You can scale any subset of actions (that not break transaction boundaries) by deploying them into other machine in a transparent way to whole system**.  

This is natural, as whole web application is composed of service's web apps and main app only publishes incoming requests to services so that they handle it. Moreover services are indepent, so they may need public data from other services, but they don't care how it will be delivered to them.  
As a result we can change displaying some widgets from making ajax call to server that response originates from, to any other address only by changing how view model for given widget is displayed.  
Other example is handling parts of post requests that not break transaction boundaries - instead of handling whole request on a single server, we can move handling logic for some actions to other machine and for example add javascript event handler to submit button. When user submits form, it will be delivered into two web servers, where each will handle some part of this request. Of course we can move handling for whole transactions so that we won't break transactions boudaries but when we don't require whole form to be in the same transaction, it may be great option for improving performance.  
Another example is introducing cqrs into some part of a service - we can change behaviour of service actions in any way and it won't have impact on other components.  

So because service's are independent from each other, we can change a way that any subset of actions within given service is handled, just by swapping service dlls in main app.
