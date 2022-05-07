# Telerik Reporting
## A Typical application of CQRS
* Please visit the CQRS Pattern wiki
## Setup
* Login Telerik account. Download and install Telerik Report Designer
* Use the Designer to create Report
## DataSource - Shared connection string
* Add a "SQL Data Source" and select "Build new data connection"
* Click the "Build..." button and connect to a SQL Server or SQL Express
* Connect to local DB during when designing report is NOT supported
* After testing the connection, click "Next"
* Select "Use as shared connection" and give the Alias same as your connection string in the appsetting.json
* In the project, it is "DDDConnectionString"
* During design time, you will use the data from your defined SQL Server
* During runtime, it will use the Connection String to connect to the same SQL DB of the running application
## Report file
* In the API project, create a folder and put the finished report definition file (*.trdp) in the folder
* set the report definition file to always copy in API project
```
  <ItemGroup>
    <None Update="Reports\FrequentUsers.trdp">
      <CopyToOutputDirectory>Always</CopyToOutputDirectory>
    </None>
  </ItemGroup>
```
## API project
* add Telerik.Reporting.Services.AspNetCore nuget
* remember to add nuget source to TFS's PackageSources_dotnet feed
## In Prpgram.cs
* Add NewtonsoftJson to AddRazorPages
* Define the folder to store report definition
```
using Telerik.Reporting.Services;
using Telerik.Reporting.Cache.File;

builder.Services.AddRazorPages().AddNewtonsoftJson();
builder.Services.AddSingleton<IReportServiceConfiguration>(sp => new ReportServiceConfiguration
{
    Storage = new FileStorage(),
    ReportSourceResolver = new UriReportSourceResolver(
                        System.IO.Path.Combine(Directory.GetCurrentDirectory(), "Reports"))
});
```
* Need to modify SwaggerGen to avoid error caused by the report APIs
```
builder.Services.AddSwaggerGen(c => {
...
    c.ResolveConflictingActions(apiDescriptions => apiDescriptions.First());
    c.IgnoreObsoleteActions();
    c.IgnoreObsoleteProperties();
    c.CustomSchemaIds(type => type.FullName);
});
```
## ReportControllers.cs 
* add the report controller 
```
using Microsoft.AspNetCore.Mvc;
using Telerik.Reporting.Services.AspNetCore;
using Telerik.Reporting.Services;

namespace API {
    [Route("reports")]
    [ApiController]
    [IgnoreAntiforgeryToken]
    public class ReportsController : ReportsControllerBase {
        public ReportsController(IReportServiceConfiguration reportServiceConfiguration)
                 : base(reportServiceConfiguration) {
        }
    }
}
```
## Client project 
* add nuget Telerik.ReportViewer.Blazor
## index.html
```
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <title>DotNet6EAA</title>
    <base href="/dotnet6EAA/" />
    <script src="https://code.jquery.com/jquery-3.3.1.min.js"></script>
    <script src="./reports/resources/js/telerikReportViewer"></script>
...

    <script src="_content/telerik.reportviewer.blazor/interop.js" defer></script>
</body>
```
## Report.razor AddRazorPages
* You can adjust Parameter Options and Position
```
@page "/Report"
@using Telerik.ReportViewer.Blazor
<PageTitle>Report</PageTitle>
<style>
    #rv1 {
        position: relative;
        width: 1000px;
        height: 800px;
    }
</style>

<ReportViewer ViewerId="rv1"
              PageMode="@PageMode.SinglePage"
              ServiceUrl="./reports"
              ReportSource="@(new ReportSourceOptions()
                              {
                                  Report = "FrequentUsers.trdp"
                              })"
              Parameters="@(new ParametersOptions { Editors = new EditorsOptions { MultiSelect = EditorType.ListView, SingleSelect = EditorType.ComboBox } })"
              ScaleMode="@ScaleMode.FitPageWidth"
              ParametersAreaPosition="@ParametersAreaPosition.Right"/>
@code {

}
```
## Add the Report Page to menu.



