# Hosting .NET6 Blazor in subsite
## index.html in the Client project
* You have to hard-code the subsite name in base tag
```
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <title>DotNet6EAA</title>
    <base href="/dotnet6EAA/" />
```
## Program.cs in the API project
* You also need to hard-code the app.UsePathBase()
* This must immediately after the builder.Build(), such that it can affect all the app.Use.... statements.
```
var app = builder.Build();
app.UsePathBase("/dotnet6EAA");
```
* For Swagger to work, we have to remove the first "swagger" from the EndPoint.
```
app.UseSwagger();
app.UseSwaggerUI(c => c.SwaggerEndpoint("v1/swagger.json", "API v1"));
```
## LaunchSettings in the API project
* This is solely for Visual Studio Debug Run
* Usually, there are two profiles, one for IIS Express and one for .NET Kestrel
* We only need to change the "launchUrl"
```
"profiles": {
    "IIS Express": {
        "commandName": "IISExpress",
        "launchBrowser": true,
        "launchUrl": "https://localhost:44355/dotnet6EAA",
        "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
        },
        "inspectUri": "{wsProtocol}://{url.hostname}:{url.port}/_framework/debug/ws-proxy?browser={browserInspectUri}"
    },
    "API": {
      "commandName": "Project",
      "launchBrowser": true,
      "launchUrl": "https://localhost:44355/dotnet6EAA",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "inspectUri": "{wsProtocol}://{url.hostname}:{url.port}/_framework/debug/ws-proxy?browser={browserInspectUri}",
      "applicationUrl": "https://localhost:44355;http://localhost:28225",
      "dotnetRunMessages": true
    }
}
```
## Reference
* https://docs.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/?view=aspnetcore-6.0&tabs=visual-studio#app-base-path
* https://brownbot.com/2021/10/18/locally-host-blazor-wasm-in-a-subsite-base-href/
