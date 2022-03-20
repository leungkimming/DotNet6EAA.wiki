# Global Exception Handling Proposed.
## Design
1. Developers cannot access production servers. The only way to received exception notification is thru SolarWinds. SolarWinds captures Windows Server's Event logs. Hence, our standard is to send all warnings & errors to Windows event log.
2. Define meaningful custom exceptions (e.g. PayslipPayMonthAlreadyExist). Try catch expected exceptions and throw custom exceptions as appropriate. Let unexpected exception bubble up. 
3. We use Windows event log "Application" and event source ".NET Runtime", such that we don't need to configure all servers.
4. We can use Event ID from 1 to 32767. Except 9998 & 9999 is reserved for unexpected errors, each application should be assigned a unique range.
5. In the API layer, define a middleware "ErrorHandler" to catch all exceptions and do triage. After triaged and handled, the exception pipeline will stop further exception handling.
<br>a. for expected business exceptions (e.g. PayslipPayMonthAlreadyExist), return a meaningful description to user and write a warning event log
<br>b. for unexpected exception (e.g. null reference), return something like "Service temporarily interrupted. Please retry. If the error persists, please call IT Help Desk" and write an 9998 event log with stack trace.
6. In the API layer, define a UseExceptionHandler "CustomUserExceptionHandler" for catching exceptions the middleware ErrorHandle failed to catch. Return similar message to user like 5.b and write an 9999 event log with stack trace.
## Implementation
* below exception pipeline (route from request to endpoint and back to response) is extracted from Microsoft document:
* https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-6.0 <br>
[[/images/exceptionpipeline.PNG]]
* middleware "ErrorHandler" will intercept exceptions, write event log and then return message to users directly, skipping all the steps, including UseExceptionHandler, in the pipeline.
* In case middleware "ErrorHandler" failes to intercept an exception, the UseExceptionHandler "CustomUserExceptionHandler" will pick it up.
* At first, I only implement UseExceptionHandler but UseExceptionHandler will blindly write an error event log with event ID '1' for all exceptions, including normal expected business transaction, such as duplicate user name. This will definitely confuse the Computer Operation colleagues.
* Hence, I implement middleware to intercept exceptions, do triage, write meaningful event logs and then stop futher exception processing, including UseExceptionHandler.
### ErrorHandler
```
public class ErrorHandler
{
    public readonly ILogger<ErrorHandler> _logger;
...
    public async Task Invoke(HttpContext context)
    {
        int _statusCode = (int)HttpStatusCode.InternalServerError;
...
        catch (Exception error)
        {
            var response = context.Response;
            response.ContentType = "application/json";
            string _message = "";

            switch (error)
            {
                case PayslipMonthAlreadyExistException ex:             //expected error
                    _logger.LogError(100, ex.Message);                 //log error with exception message and an unique assigned Event ID
                    _statusCode = (int)HttpStatusCode.BadRequest;      //return http bad request 404
                    _message = ex.Message;                             //return exception message to user
                    break;
                case UserAlreadyExistException ex:
                    _logger.LogWarning(10, ex.Message);
                    _statusCode = (int)HttpStatusCode.BadRequest;
                    _message = ex.Message;
                    break;
                default:                                                        //unexpected error
                    _logger.LogError(9999, error.Message + error.StackTrace);   //log error with exception error, stack trace and event ID 9999
                    _statusCode = (int)HttpStatusCode.InternalServerError;      //return http server error 500
                    _message = "Error:" + _statusCode                           //return generic error to user
                        + ", Service temporarily interrupted. Please retry. If the error persists, please call IT Help Desk";
                    break;
            }
            response.StatusCode = _statusCode;
            var result = JsonSerializer.Serialize(new { message = _message });
            await response.WriteAsync(result);
        }
    }
}
```
### appsettings.json
```
  "EventLog": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
```
### CustomUserExceptionHandler
* this handler will only handle unexpected exceptions the middleware failed to handle. Hence, it will write an error event log with ID 9999.
```
    public static class CustomUserExceptionHandler
    {
        private static ILogger<CustomUserException> _logger { get; set; }
        public static void Init(ILogger<CustomUserException> logger)
        {
            _logger = logger;
        }
        public static void UseCustomExceptions(this IApplicationBuilder app) {
            app.Use(HandleExceptionResponse);
        }

        private static Task HandleExceptionResponse(HttpContext httpContext, Func<Task> next)
        {
            // Exception handler middleware has everything already set up for us
            var exceptionDetails = httpContext.Features.Get<IExceptionHandlerFeature>();
            var exceptionError = exceptionDetails?.Error;
            var exceptionHandlerPathFeature = httpContext.Features.Get<IExceptionHandlerPathFeature>();
            var error = exceptionHandlerPathFeature.Error;

            // add custom logic here
            var response = httpContext.Response;
            response.ContentType = "application/json";
            int _statusCode = (int)HttpStatusCode.InternalServerError;
            string _message = "";

            switch (error)
            {
                default:
                    _logger.LogError(9999, error.Message + "\n" + error.StackTrace);
                    _statusCode = (int)HttpStatusCode.InternalServerError;
                    _message = "Error:" + _statusCode + ", Service temporarily interrupted. Please retry. If the error persists, please call IT Help Desk";
                    break;
            }

            response.StatusCode = _statusCode;
            var result = JsonSerializer.Serialize(new { message = _message });
            response.WriteAsync(result);

            return Task.CompletedTask;
        }
    }
```
### program.cs
* Since CustomUserExceptionHandler is a static class, we can't inject logger by contractor. Hence, we use another class 'CustomUserException' to inject logger to CustomUserExceptionHandler
```
builder.Services.AddSingleton<CustomUserException>();
```
* These two exception handler must be registered in the following order:
```
app.Services.GetService<CustomUserException>(); // inject logger to the CustomUserException static class
app.UseExceptionHandler(err => err.UseCustomExceptions());
app.UseMiddleware<ErrorHandler>();
```
* Add Event Log
```
builder.Logging.ClearProviders();
builder.Logging.AddEventLog(eventLogSettings =>
{
    eventLogSettings.SourceName = ".NET Runtime";
});
```
### Define meaningful business exceptions
```
namespace Common.Shared
{
    public class UserAlreadyExistException : Exception
    {
        public UserAlreadyExistException() { }

        public UserAlreadyExistException(string user)
            : base(String.Format("User Name {0} already exist", user))
        {
        }
    }
```
### In Service, throw custom business exceptions
```
public async Task<AddUserResponse> AddNewAsync(AddUserRequest model)
{
    var repository = UnitOfWork.AsyncRepository<User>();
    var checkuser = await repository.GetAsync(x => x.UserName == model.UserName);
    if (checkuser != null)
    {
        throw new UserAlreadyExistException(model.UserName);
    }
```
### Controller (let exceptions bubble up)
```
[HttpPost(Name = "AddNewUser")]
public async Task<IActionResult> Add([FromBody] AddUserRequest request)
{
    AddUserResponse response = await _service.AddNewAsync(request);
    return Ok(response);
}
```
### Blazor UI check http status code
```
...
<p hidden=@(_message == "") style="white-space: pre-line" >@_message</p>
...
@code {
    var response = await Http.GetAsync("users?Search=" + _getUser.Search);
    var content = await response.Content.ReadAsStringAsync();
    if (!response.IsSuccessStatusCode)
    {
        _message = content;       // return error prepared by ErrorHandler to user
    }
    else
    {
        users = JsonSerializer.Deserialize<UserInfoDTO[]>(content, new JsonSerializerOptions { PropertyNameCaseInsensitive = true });
    }
```
## Sample Event Log developers will be receiving
* Unexpected errors
[[/images/exception.PNG]]
* Expected errors<br>
[[/images/exception1.PNG]]

# some more references:
* https://ivanstambuk.github.io/asp.net/2020/07/28/ASP.NET-Core-global-exception-handling-gotchas.html

* https://docs.microsoft.com/en-us/archive/blogs/brandonh/using-middleware-to-trap-exceptions-in-asp-net-core?source=docs