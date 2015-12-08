### Service separation

System is divided into separate services. Each service has its own data within its own database (or database schema), and can perform operations on this data.
There is no data duplication between services - ie. customer's name is only in one service and no other service knows it.
This results in conclusion that when comes to displaying data to a user, the service itself must render its data, because it's the only one that knows what values should be displayed.

### UI composition

![Amazon example](https://www.google.pl/search?q=composite+ui&espv=2&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjap5m0ms3JAhVMCSwKHUXDCXcQ_AUIBygB&biw=1745&bih=925#imgrc=uIS-DnjvdzsIXM%3A)