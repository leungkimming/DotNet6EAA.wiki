# Environment Dependent Application Parameters
* Many parameters are environment dependent, such as connection string, secret keys and passwords.
* In the days of traditional IIS web sites, we maintain a top level web.config with location to inject these variables into the application, such that the same application codebase can have different parameters under different environments.
* In .NET 6, this mechanism is missing!
## Enviroment Variables in Web.config
* This is to store the non-confidential environment parameters, such as "ASPNETCORE_ENVIRONMENT"
### The typical web.confing
```
<configuration>
  <location path="." inheritInChildApplications="false">
    <system.webServer>
      <handlers>
        <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
      </handlers>
      <aspNetCore processPath="dotnet" arguments=".\P1.API.dll" stdoutLogEnabled="true" stdoutLogFile=".\logs\stdout" hostingModel="inprocess">
        <environmentVariables>
            <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Development"/>
        </environmentVariables>
      </aspNetCore>
    </system.webServer>
  </location>
</configuration>
```
* Note that "ASPNETCORE_ENVIRONMENT" is not equivalent to conventional "Development" & "Production".
* It is rather the BUILD Environment - Debug or Release.
    * Debug = Development
    * Release = Production
* It is used inside our code the determine whether to enable some debug features, such as 
```
if (app.Environment.IsDevelopment()) {
    app.UseSwagger();
    app.UseSwaggerUI(c => c.SwaggerEndpoint("v1/swagger.json", "API v1"));
    app.UseWebAssemblyDebugging();
}
```
### How to determine Enviroment Variables in the Build Pipeline?
* This is by the "Build Configuration" parameter.
* You can define different parameters besides Debug and Release but you have to define them in Visual Studio's Configuration Manager, together with the CPU type.
* Then, create a corresponding "Web.{Build Configuraiton}.config" file for each build configuration.
    * "web.config" - usually, this is the default for developers. Since we won't create a "web.debug.config" file. MSBuild will use the default.
    * "web.release.config" - usually, this is the "non-debug" mode with all debug feature removed.
* Then, set the desire Build Configuration in the TFS Build Pipeline Parameter.
[[images/buildParm.png]] 
## Appsettings.json
* This is to store CONFIDENTIAL environment variables, such as connections string, secret & passwords.
* It can store other parameters as well
* For example
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "CorsOrigins": [ "https://localhost:7180;http://localhost:5230" ],
  "AllowedHosts": "*",
  "Environment" : "Development",
  "ConnectionStrings": {
    "DDDConnectionString": "Server=(localdb)\\ProjectsV13;Database=DDDSample;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "JwtConfig": {
    "SigningKey": "mgilf7VhqsSCkA5QBtF2EOTyw1mfbBkJ",
    "EncryptKey": "ZQ1KwcSpTuHbIvch4sNjNUO6512jrb1a"
  } //https://www.browserling.com/tools/random-string
}
```
* Here, Environment is to indentify the Application Environment - SIT, UAT, Conversion, Production, Audit, etc
* Environment should be shown clearly upon launch
* Connection string and secret should be different in different Applicaiton Environment.
### How to determine Appsettings in the Release Pipeline
* This is by using the "File Transform" task of the Release.
[[images/FileTransform.png]] 
    * Yon find the Package or Folder from the Copy Web Host task
    * XML translation is useful to Web.config but unfortunately, it does not support <aspNetCore> yet
    * Appsettings.json format is JSON
    * Target file to transform is Appsettings.json
* Define the parameters in TFS Build Variables as "JSONPath", for example
[[images/releaseParm.png]] 
## References
* https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/transform-webconfig?view=aspnetcore-6.0
* https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/file-transform?view=azure-devops



https://docs.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/?view=aspnetcore-6.0&tabs=visual-studio#app-base-path

https://brownbot.com/2021/10/18/locally-host-blazor-wasm-in-a-subsite-base-href/

https://docs.microsoft.com/en-gb/archive/blogs/ericparvin/msbuild-syntax-for-creating-web-deploy-packages-and-_publishedwebsite-folder-for-tfs-builds

