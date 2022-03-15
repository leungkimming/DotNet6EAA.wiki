# force NTLM authentication
## API project - add library
* Microsoft.AspNetCore.Authentication.Negotiate
## Program.cs
`using Microsoft.AspNetCore.Authentication.Negotiate;`
`using Microsoft.AspNetCore.Mvc.Authorization;`
`builder.Services.AddAuthentication(NegotiateDefaults.AuthenticationScheme)`
   `.AddNegotiate();`

`builder.Services.AddAuthorization(options =>`
`{`
    `options.FallbackPolicy = options.DefaultPolicy;`
`});`
