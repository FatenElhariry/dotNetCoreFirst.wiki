.csproj ==> no longer contain declaration of files and folders used in the project and all file in the range of the project will be in the solution

Hosing can be in iis,Apache,Docker and self host in you process 

To get the type current running hosting process 
> System.Diagnostics.Process.GetCurrentProcess().ProcessName
> <AspNetCoreHostingModel>InProcess</AspNetCoreHostingModel>

inProcess will be hosted in iis 
inprocess hosting is better than outprocess hosting 
To Use Out process hosting 👍 

**AspNetCoreHostingModel**  ==> we can change it to OutOfProcess
or delete the tag because the default is out of process 

# OutOfProcess can be 
1. internal web server like kestrel 
2. external web server like (Nginx,docker,iis)

