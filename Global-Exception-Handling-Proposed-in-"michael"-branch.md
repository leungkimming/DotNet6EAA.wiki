# Global Exception Handling Proposed.
## Overview
1. Developers cannot access production servers. The only way to received exception notification is thru SolarWinds. SolarWinds captures Windows Server's Event logs. Hence, our standard is to send all warnings & errors to Windows event log.
2. Define meaningful custom exceptions (e.g. PayslipPayMonthAlreadyExist). Try catch expected exceptions and throw custom exceptions as appropriate. Let unexpected exception bubble up. 
3. We use Windows event log "Application" and event source ".NET Runtime", such that we don't need to configure all servers.
4. ".NET Runtime" event source allows us to use Event ID from 1 to 32767. Except 9999 is reserved for unexpected errors, each application should be assigned a unique range.
5. In the API layer, use a middleware "ErrorHandler" to catch all and do triage.
<br>a. for expected business exceptions (e.g. PayslipPayMonthAlreadyExist), return a meaningful description to user and write a warning event log
<br>b. for unexpected exception (e.g. null reference), return something like "Service temporarily interrupted. Please retry. If the error persists, please call IT Help Desk" and write an error log with stack trace to event log.
## Implementation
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
### program.cs
* Add Event Log
```
builder.Logging.ClearProviders();
builder.Logging.AddEventLog(eventLogSettings =>
{
    eventLogSettings.SourceName = ".NET Runtime";
});

```
* 
