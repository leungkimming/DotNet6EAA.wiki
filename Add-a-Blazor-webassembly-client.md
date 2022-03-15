# Add a Blazor webassembly client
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
