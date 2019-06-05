## Installing

To get started, you must install it along with one of the available adapters.

#### Nuget
```
Install-Package XLogger.AspNetCore
Install-Package XLogger.Adapters.Console
```

#### .NET CLI
```
dotnet add package XLogger.AspNetCore
dotnet add package XLogger.Adapters.Console
```

## How to Use

You can register the XLogger in two ways.
In the ```CreateWebHostBuilder``` method in the ``` Program.cs``` class.

Use the **```UseXLogger()```** extension method and be sure to pass as a parameter which adapters you want to use.

Using only one adapter:
```csharp
using XLogger;
...

public class Program
{
    public static void Main(string[] args) =>
	CreateWebHostBuilder(args).Build().Run();

    public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
	WebHost.CreateDefaultBuilder(args)
	    .UseStartup<Startup>()
	    .UseXLogger(options => options.AddConsole());
}
```

Using two adapters (In this example you will need to install the ```XLogger.Adapters.MongoDB``` package):
```csharp
using XLogger;
...

public class Program
{
    public static void Main(string[] args) =>
	CreateWebHostBuilder(args).Build().Run();

    public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
	WebHost.CreateDefaultBuilder(args)
	    .UseStartup<Startup>()
	    .UseXLogger(options => 
	    {
		options.AddConsole();
		options.AddMongoDB();
	    });
}
```