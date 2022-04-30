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
![img](./images/buildParm.png) 
### How to Transform web.release.config to web.config?
* web.release.config contains the transformation logic
* strictly follow the exact xml structure in web.config
* define xdt:locator to match the "name"
* define xdt:SetAttributes to set the value to "Production"
```
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <location path="." inheritInChildApplications="false">
    <system.webServer>
      <aspNetCore>
        <environmentVariables>
          <environmentVariable name="ASPNETCORE_ENVIRONMENT" 
                               value="Production"
                               xdt:Locator="Match(name)" 
                               xdt:Transform="SetAttributes" />
        </environmentVariables>
      </aspNetCore>
    </system.webServer>
  </location>
</configuration>
```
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
  "AppEnvironment": "Desktop",
  "Build": "0000",
  "ConnectionStrings": {
    "DDDConnectionString": "Server=(localdb)\\ProjectsV13;Database=DDDSample;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "JwtConfig": {
    "SigningKey": "mgilf7VhqsSCkA5QBtF2EOTyw1mfbBkJ",
    "EncryptKey": "ZQ1KwcSpTuHbIvch4sNjNUO6512jrb1a"
  } //https://www.browserling.com/tools/random-string
}
```
* Here, AppEnvironment is to indentify the Application Environment - SIT, UAT, Conversion, Production, Audit, etc
* It is set in TFS's Release "Stage"
* Environment should be shown clearly upon launch
* Build is the TFS Release Pipeline's Release Number
* Connection string and secret should be different in different Applicaiton Environment.
### How to determine Appsettings in the Release Pipeline
* This is by using the "File Transform" task of the Release.
![img](./images/FileTransform.png) 
    * Yon find the Package or Folder from the Copy Web Host task
    * XML translation is useful to Web.config but unfortunately, it does not support aspNetCore yet
    * Appsettings.json format is JSON
    * Target file to transform is Appsettings.json
* Define the parameters in TFS Build Variables as "JSONPath", for example
![img](./images/releaseParm1.png) 
* Note that we can put a "lock" in the variable to encrypt it.
* The $(Release.EnvironmentName) is the Release Stage:
![img](./images/releaseParm.png)
## References
* https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/transform-webconfig?view=aspnetcore-6.0
* https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/utility/file-transform?view=azure-devops
