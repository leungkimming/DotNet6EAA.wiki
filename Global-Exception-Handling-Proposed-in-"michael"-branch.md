# Global Exception Handling Proposed.
## Overview
1. Developers cannot access production servers. The only way to received exception notification is thru SolarWinds. SolarWinds captures Windows Server's Event logs. Hence, our standard is to send all warnings & errors to Windows event log.
2. Define meaningful custom exceptions (e.g. PayslipPayMonthAlreadyExist). Try catch expected exceptions and throw custom exceptions as appropriate. Let unexpected exception bubble up. 
3. We use Windows event log "Application" and event source ".NET Runtime", such that we don't need to configure all servers.
4. ".NET Runtime" event source allows us to use Event ID from 1 to 32767. Except 9999 is reserved for unexpected errors, each application should be assigned a unique range.
5. In the API layer, use a middleware to catch all and do triage.
<br>a. for expected business exceptions (e.g. PayslipPayMonthAlreadyExist), return a meaningful description to user and write a warning event log
<br>b. for unexpected exception (e.g. null reference), return something like "Service temporarily interrupted. Please retry. If the error persists, please call IT Help Desk" and write an error log with stack trace to event log.
## Implementation


