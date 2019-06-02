Dependency Injection is a core part of Volte. It handles instantiation of Volte's Services automatically and passes around a single instance for reuse.

Volte already has an [`IServiceProvider`](https://docs.microsoft.com/en-us/dotnet/api/system.iserviceprovider?view=netframework-4.8). To add a Service into Volte's `ServiceProvider`, you should use the `ServiceAttribute` attribute. This attribute follows the signature `[Service(string name, string purpose)]`. `name` is the name of the Service, and `purpose` is the purpose of the service, essentially explaining what it does. Note that purpose isn't used yet; but it will be in the future so you should specify it anyways.

Example: 
```cs
[Service("Music", "The main Service for handling music playback, queuing, and more.")] 
public sealed class MusicService {}
```

Services can be under any namespace (however if you're PR'ing then you should put it under `Volte.Services`), as the extension method for adding Services via reflection just checks if the type has the attribute and ignores namespace.

## Injecting into a Service 
To have Services handled by DI injected into your service, you need to add them as fields and a constructor.
Example:
```cs
private readonly LoggingService _logger;

public AutoroleService(LoggingService loggingService) 
{
    _logger = loggingService;
}
```
This will, upon creation of AutoroleService, inject the `_logger` property, using the shared instance of `LoggingService` as opposed to just `new LoggingService()`.

## Injecting into a Command

A public, publicly-settable property will suffice.
If you, for example, needed the `ModLogService` in a Command class, you'd do the following:
```cs

public partial class UtilityModule : VolteModule 
{
    public ModLogService ModLogService { get; set; }

    //ooga booga command stuff

}
```
Once you do that, you can use the shared instance of ModLogService in your command.
You can also do constructor injection in commands, but you can **NOT** do property injection in Services.





