This is description of simple deployment on developers machine for developing purposes.  

Because we are composing separate web applications into one, we want to be able to find eg service physical view files without long paths in different parts of our operation system, so all needed resources should be relatively close to main application's resources.  
In this project there are two rules where files are deployed to.  

First, for service views, areas, static content, scripts, etc in main web app folder, next to its all folders, it is created folder named after servicename with "Service" suffix, because each service has unique name in a system and it is forbidden to create folder with "Service" suffix in main application. From a given service all files will be copied into this specific folder preserving their original path, so views will be accessed at ~/ServiceNameService/Views/, areas at ~/ServiceNameService/Areas/, scripts at ~/ServiceNameService/Scripts, etc. With this we can use conventions when for example creating view engine for a service - it will find its resources under the same path as if it was hosted separately, only prefixed with its servicenameService folder, so it is quite naturally.  

Second, each service web app's bin folder containig all dependencies and config files will be copied into folder named the same as previously - service name with "Service" suffix, that will be placed in bin folder of main app. In this way, all services will be placed in different folder with its dependencies, not conflicting with each other and main application, and can be easily accessed with relative paths.  

In project, for development purposes, there are simple postbuild commands in each visual studio service web app, eg for CustomerService:  
```
xcopy "$(TargetDir)*" “$(SolutionDir)src\Web\bin\CustomersService\” /s /i /y
xcopy “$(ProjectDir)Views” “$(SolutionDir)src\Web\CustomersService\Views\” /s /i /y
xcopy “$(ProjectDir)Areas” “$(SolutionDir)src\Web\CustomersService\Areas\” /s /i /y
xcopy “$(ProjectDir)Scripts” “$(SolutionDir)src\Web\CustomersService\Scripts\” /s /i /y
```  