# Loggings
```diff
- Security Warning! - unintentional exposing confidential data to unauthorized person
```
* You may log as many as possible for debugging / troubleshooting during development
* You may forget to remove these logging when release to production
* Logs can easily be access by unauthorized person
## IIS log
* It is relatively safe as it only expose the user's login ID, URL, data/time of access & result
* https://docs.microsoft.com/en-us/iis/configuration/system.webserver/httplogging
* Define in
    * IIS
    * Web.config
    * C# code
## .NET6 UseHttpLogging
* https://devblogs.microsoft.com/dotnet/asp-net-core-updates-in-net-6-preview-4/#http-logging-middleware
* <b>Below only logs below but Querystring may be dangerous (e.g. calling /users/layoff?staff=Michael)</b>
    * Request path
    * Status code
    * Querystring
    * Headers
```
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    app.UseHttpLogging();
}
```
```diff
- Below is very dangerous. MUST put in under NON-PRODUCTION
```
```
if (app.Environment.IsDevelopment() || builder.Environment.IsEnvironment("SpecFlow"))
{
    services.AddHttpLogging(logging =>
    {
        // Customize HTTP logging here.
        logging.LoggingFields = HttpLoggingFields.All;
        logging.RequestHeaders.Add("My-Request-Header");
        logging.ResponseHeaders.Add("My-Response-Header");
        logging.MediaTypeOptions.AddText("application/javascript");
        logging.RequestBodyLogLimit = 4096;
        logging.ResponseBodyLogLimit = 4096;
    });
}
```
## Custom Logging in program.cs
* https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-6.0
* add logging providers
    * Console
    * Debug
    * EventSource
    * EventLog
```
var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Logging.AddConsole();
```
* In Global exception handler
* Note that we usually will give Logger a category using the Class' name

```
    public class ErrorHandler
    {
        public readonly ILogger<ErrorHandler> _logger;
        public ErrorHandler(RequestDelegate next, ILogger<ErrorHandler> logger)
        {
            this._logger = logger;
        }

        public async Task Invoke(HttpContext context)
        {
...
                switch (error)
                {
                    case PayslipMonthAlreadyExistException ex:
                        _logger.LogError(100, ex.Message);
```
* Controlling logging level in appsetting.development/production.json
* Levels are:
    * Trace
    * Debug
    * Information
    * Warning
    * Error
    * Critical
    * None
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```
## dotnet trace tooling
* 
```
dotnet trace collect -p {PID} 
    --providers Microsoft-Extensions-Logging:{Keyword}:{Provider Level}
        :FilterSpecs=\"
            {Logger Category 1}:{Category Level 1};
            {Logger Category 2}:{Category Level 2};
            ...
            {Logger Category N}:{Category Level N}\"
```


