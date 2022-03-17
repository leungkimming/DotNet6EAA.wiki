# Global Exception Handling Proposed.
## Overview
1. Developers cannot access production servers. The only way to received exception notification is thru SolarWinds. SolarWinds captures Windows Server's Event logs. Hence, our standard is to send all warnings & errors to Windows event log.
2. Define meaningful custom exceptions (e.g. PayslipPayMonthAlreadyExist). Try catch expected exceptions and throw custom exceptions as appropriate. Let unexpected exception bubble up. 
3. In the API layer, use a middleware to catch all and do triage.
<br>3.1 for expected business exceptions (e.g. PayslipPayMonthAlreadyExist), return a meaningful description to user and write a warning event log
<br>3.2 for unexpected exception (e.g. null reference), return something like "Service temporarily interrupted. Please retry. If the error persists, please call IT Help Desk" and write an error log with stack trace to event log.
## Implementation


