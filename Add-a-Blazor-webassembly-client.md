# Add a Blazor webassembly client
* Blazor webassembly is only one of the options for UI, although it is recommended because of the industrial trend of webassembly. Blazor client can be replaced by ReactJS or MAUI.
## API project - add libraries
* Microsoft.AspNetCore.Components.WebAssembly.Server -> host the client
* Newtonsoft.Json -> for client error handling
* "..\Client\Client.csproj" -> the client itself
## Program.cs
* builder.Services.AddControllers(); ->builder.Services.AddControllersWithViews();
* builder.Services.AddRazorPages();
* app.UseWebAssemblyDebugging();
* app.UseBlazorFrameworkFiles();
* app.UseStaticFiles();
* app.MapRazorPages();
* app.MapFallbackToFile("index.html");
* app.UseRouting(); -> must be before app.UseAuthentication() & app.UseAuthorization()
## API launchSettings.json
* This is required to debug Blazor code. Windows authentication is enforced by Program.cs
```
    "windowsAuthentication": true,
    "anonymousAuthentication": true,
```
* Align ports in both Client & API launchSettings
```
      "applicationUrl": "http://localhost:28225",
      "sslPort": 44355
```
* Set start up page as Blazor client and not Swagger UI. Uncomment to revert
```
      // uncomment below to start with swagger UI
      //"launchUrl": "swagger",
```
* Add to both IIS Express and API profile to enable Blazor debugging
```
      "inspectUri": "{wsProtocol}://{url.hostname}:{url.port}/_framework/debug/ws-proxy?browser={browserInspectUri}"
```
* Ensure ports aligned
```
"applicationUrl": "https://localhost:44355;http://localhost:28225"
```
## Controllers -> return error to Blazor client
```
            AddUserResponse response;
            try
            {
                response = await _service.AddNewAsync(request);
            } catch (UserAlreadyExistException ex)
            {
                return BadRequest(ex.Message);
            }
            return Ok(response);
```
## Blazor page to handle exception
```
        var result = await Http.PostAsJsonAsync("users", _newuser);
        if (result.IsSuccessStatusCode)
        {
            AddUserResponse response = await result.Content.ReadFromJsonAsync<AddUserResponse>();
            _message = "Created ID:" + response.Id;
        } else {
            _message = "Error: " + await result.Content.ReadAsStringAsync();
        }
```