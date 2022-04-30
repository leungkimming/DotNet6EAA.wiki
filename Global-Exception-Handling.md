# Global Exception Handling Proposed.
## Design
* Developers cannot access production servers. The only way to received exception notification is thru SolarWinds. SolarWinds captures Windows Server's Event logs. Hence, our standard is to send all warnings & errors to Windows event log.
* Define meaningful custom exceptions (e.g. PayslipPayMonthAlreadyExist). Try catch expected exceptions and throw custom exceptions as appropriate. Let unexpected exception bubble up. 
* We use Windows event log "Application" and event source ".NET Runtime", such that we don't need to configure all servers.
* We can use Event ID from 1 to 32767. Except 9998 & 9999 is reserved for unexpected errors, each application should be assigned a unique range.
* In the API layer, define a middleware "ErrorHandler" to catch all exceptions and do triage. After triaged and handled, the exception pipeline will stop further exception handling.
    * for expected business exceptions (e.g. PayslipPayMonthAlreadyExist), return a meaningful description to user and write a warning event log
    * for unexpected exception (e.g. null reference), return something like "Service temporarily interrupted. Please retry. If the error persists, please call IT Help Desk" and write an 9998 event log with stack trace.
* In the API layer, define a "ErrorController" for UseExceptionHandler to catch exceptions the middleware ErrorHandle failed to catch. Return similar message to user like 5.b and write an 9999 event log with stack trace.
## Implementation
* below exception pipeline (route from request to endpoint and back to response) is extracted from Microsoft document:
* https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-6.0 <br>
![img](./images/exceptionpipeline.PNG)
* middleware "ErrorHandler" will intercept exceptions, write event log and then return message to users directly, skipping all the steps, including UseExceptionHandler, in the pipeline.
* In case middleware "ErrorHandler" failes to intercept an exception, the UseExceptionHandler calls teh "ErrorController" to pick it up.
* At first, I only implement UseExceptionHandler but UseExceptionHandler will blindly write an error event log with event ID '1' for all exceptions, including normal expected business transaction, such as duplicate user name. This will definitely confuse the Computer Operation colleagues.
* Hence, I implement middleware to intercept exceptions, do triage, write meaningful event logs and then stop futher exception processing, including UseExceptionHandler.
### ErrorHandler
```
public class ErrorHandler
{
    public readonly ILogger<ErrorHandler> _logger;
    public string? RequestId { get; set; }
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
                    _logger.LogWarning(100, ex.Message);                 //log error with exception message and an unique assigned Event ID
                    _statusCode = (int)HttpStatusCode.BadRequest;      //return http bad request 404
                    _message = ex.Message;                             //return exception message to user
                    break;
                case UserAlreadyExistException ex:
                    _logger.LogWarning(10, ex.Message);
                    _statusCode = (int)HttpStatusCode.BadRequest;
                    _message = ex.Message;
                    break;
                default:                                                        //unexpected error
                    RequestId = Activity.Current?.Id ?? context.TraceIdentifier;
                    _logger.LogError(9998, error.Message + "\n" + error.StackTrace);
                    _statusCode = (int)HttpStatusCode.InternalServerError;
                    _message = String.Format(@"Service temporarily interrupted.Please report the problem to IT Help Desk with Trace Id ""{0}""", 
                        RequestId);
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
### ErrorController
* UseExceptionHandler will call this ErrorController only to handle unexpected exceptions the middleware failed to handle. Hence, it will write an error event log with ID 9999.
* It will display the trace Id for users to report to service desk. The trace Id will also appears in Event Log. Hence, developers can easily correlate the event log with user's incident.
```
namespace API.Controllers
{
    [ApiController]
    [Route("Error")]
    public class ErrorController : ControllerBase
    {
        public readonly ILogger<ErrorHandler> _logger;
        public string? RequestId { get; set; }
        public ErrorController(ILogger<ErrorHandler> logger)
        {
            this._logger = logger;
        }

        [AllowAnonymous]
        [HttpPost(Name = "Error")]
        public IActionResult Error()
        {
            RequestId = Activity.Current?.Id ?? HttpContext.TraceIdentifier;
            var context = HttpContext.Features.Get<IExceptionHandlerPathFeature>();
            if (context != null)
            {
                var ex = context.Error;
                _logger.LogError(9999, context.Path + ex.Message + "\n" + ex.StackTrace);
                return StatusCode(StatusCodes.Status500InternalServerError, String.Format(
                    @"Service temporarily interrupted.Please report the problem to 
                        IT Help Desk with Trace Id ""{0}""", RequestId) 
                    );
            }

            return Ok(Problem(statusCode: 200, detail: ""));
        }
    }
}
```
### program.cs
* Add Event Log
```
builder.Logging.ClearProviders();
builder.Logging.AddEventLog(eventLogSettings =>
{
    eventLogSettings.SourceName = ".NET Runtime";
});
```
* These two exception handlers must be registered in the following order:
```
app.UseExceptionHandler("/Error");
app.UseMiddleware<ErrorHandler>();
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
* Expected error UI<br>
![img](./images/expected2.PNG)
* Expected error event log<br>
![img](./images/expected1.PNG)
* Unexpected error UI
* User report Trace Id<br>
![img](./images/unexpected1.PNG)
* Unexpected error catch by middleware
* Use Trace Id to correlate<br>
![img](./images/unexpected2.PNG)
* Unexpected error catch by UseExceptionHandler
* Use Trace Id to correlate<br>
![img](./images/unexpected.PNG)