# Negotiate/NTLM Authentication and Policy-Based Authorization with JWE (JSON Web Encrypted)
## Negotiate/NTLM Authentication
* We keep both NTLM & Negotiate for Authentication in Production
* in development, we use only Negotiate because IIS express doesn't support both
* SpecFlow use jwt and not Negotiate authentication
* in program.cs
```
builder.Services.AddAuthentication(HttpSysDefaults.AuthenticationScheme);
builder.Services.AddAuthentication(IISServerDefaults.AuthenticationScheme);
if (!builder.Environment.IsDevelopment()) {
    builder.WebHost.UseHttpSys(options => {
        options.Authentication.Schemes = AuthenticationSchemes.Negotiate | AuthenticationSchemes.NTLM;
        options.Authentication.AllowAnonymous = false;
    });
}

if (builder.Environment.IsEnvironment("SpecFlow")) {
    builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer();
} else {
    builder.Services.AddAuthentication(NegotiateDefaults.AuthenticationScheme)
       .AddNegotiate();
}
builder.Services.AddAuthorization(options => {
    options.FallbackPolicy = options.DefaultPolicy;
});
...
app.UseAuthentication();
app.UseAuthorization();
```
* The 3 Authentication schemes are to enable execution in:
    * IIS Express
    * IIS Server
    * Kestrel
## Authorization considerations:
### Caching user access rights
* Using the login Id from authentication to search DB for access right per API call may affect performance
* Caching user access rights on server may limit future scalability, e.g. load balancing, micro-service
* A secure way is to store Jason Web Encrypted (JWE) token in http-only cookie for client to post back to server
### Security conderations
* For using JWE token for authentication as well, we need fast expiring token with long living JWE refresh token
* We need to store refresh token in DB; validate and update after use and housekeep them
* As we use NTLM/Negotiate as authentication and JWE only to store user access rights, JWE token can live longer and expiring them is for renewing user access rights, in case they are changed in DB
* Since the jwt cookie is http-only, hacker can use script to steal jwt cookie.
* Hacker cannot use other user's JWE to manipulate access rights because LoginId is sealed into the JWE token using the JWE secret key unknown to the client. Before trusting JWE token's claims, below is checked first:
```
// Avoid hacker using other user's claims. Check the NTLM/Negotiate login user against the name in the JWE token
if (context.User.Identity.Name ==
    jwtToken.Claims.Where(c => c.Type == ClaimTypes.Name).Select(c => c.Value).SingleOrDefault())
{
    Array.ForEach(jwtToken.Claims.Where(c => c.Type == ClaimTypes.Role)
        .ToArray(), c => ((ClaimsIdentity)context.User.Identity).AddClaim(c));
}
```
## Setup Claims using JWE
* User must be first authenticated by NTLM/Negotiate and use user's unique LoginId to retrieve a set of claims from the user's profile stored in DB
* The authorization claims is then stored in JWE cookie between transactions until expired
* Besides claims, user profile data, such as staff Id, can be store in Claims
* Upon expiry, the claims will be refreshed from DB again, in case there are changes
* Before expiry, the reserve a way to force a refresh of jwt token in case access right is changed
* The expiry is initially set to 4 hours but can be adjusted. Set shorter for testing purpose
* Note that JWE is solely for authorization and not for authentication. Hence, there is no need to expiry it quickly and force the use of refresh token for security
* Every transaction is authenticated by NTLM/Negotiate first and then add the claims from JWE
### JWE Security
* There are two types of JWT.
* JSON Web Token (JWT) - base64 encoded data with signature of the content
* JSON Web Encryption (JWE) - encrypted data with signature of the content
* You can use Swagger UI to copy the JWE and use online base64 decoder to try out
* For JWE, we need to provide two keys - encryption key and signing key
* in program.cs, add jwt bearer header and CustomHeaderSwaggerAttribute. Not used. Just for experiment
```
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo { Title = "API", Version = "v1" });
    c.OperationFilter<CustomHeaderSwaggerAttribute>();
    c.AddSecurityDefinition("Bearer", new Microsoft.OpenApi.Models.OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = Microsoft.OpenApi.Models.SecuritySchemeType.Http,
        Scheme = "Bearer",
        BearerFormat = "JWT",
        In = Microsoft.OpenApi.Models.ParameterLocation.Header,
        Description = "JWT Authorization header using the Bearer scheme."
    });
    c.AddSecurityRequirement(new Microsoft.OpenApi.Models.OpenApiSecurityRequirement
    {
        {
                new Microsoft.OpenApi.Models.OpenApiSecurityScheme
                {
                    Reference = new Microsoft.OpenApi.Models.OpenApiReference
                    {
                        Type = Microsoft.OpenApi.Models.ReferenceType.SecurityScheme,
                        Id = "Bearer"
                    }
                },
                new string[] {}
        }
    });
});
```
### Add required JWE components
* in appsettings.json, define signing and encryption key
* for AES128,SHA256, the key length must be exactly 16 characters
* for AES256,SHA512, the key length must be exactly 32 characters
* the longer the keys, the longer the JWE token in the cookie
```
  "JwtConfig": {
    "SigningKey": "gfJDliGczhnaTuoKWrHLczInzrawsxzR",
    "EncryptKey": "PBorGDSaLgIVQiujdsekhqAXhONCaeUK"
  } //https://www.browserling.com/tools/random-string

```
* define a RefreshToken in Business layer. Refresh tokens need to be saved to DB and update upon use. However, it is not used with explaination above. It is define for completness
```
    public class RefreshToken : BaseEntity<int>
    {
        public int Id { get; set; }
        public string UserId { get; set; }
        public string Token { get; set; }
        public string JwtId { get; set; }
        public bool IsUsed { get; set; }
        public bool IsRevorked { get; set; }
        public DateTime AddedDate { get; set; }
        public DateTime ExpiryDate { get; set; }

        [ForeignKey(nameof(UserId))]
        public User User {get;set;}
    }
```
* Define DTO RefreshTokenResponse for returning token expiry & refresh token
```
public class RefreshTokenResponse {
    public DateTime? TokenExpiry { get; set; }
    public string sRefreshToken { get; set; }
    public bool Success { get; set; }
    public string Message { get; set; }
}
```
* Define the JWTUtil class to encapsulate all JWT details
* Throw exception if jwt coolie exceed 4096 bytes
```
public interface IJWTUtil
{
    // Constructor will first setup the jwt keys from appsetting.json

    // validate the JWE token cookie in Http request
    // if valid, return the decrypted & decoded token and keep using the original encrypted jwt token cookie
    public bool ValidateToken(HttpRequest request, out JwtSecurityToken jwtToken, out string token);

    // generate JWE token using login Id and claims
    public AuthResult GenerateJwtToken(string user, List<Claim> claims);
}
```
* define signing and encryption keys and algorithms
```
var signingKey = Encoding.ASCII.GetBytes(config.GetSection("JwtConfig:SigningKey").Value);
var encryptKey = Encoding.ASCII.GetBytes(config.GetSection("JwtConfig:EncryptKey").Value);
signingCredentials = new SigningCredentials(new SymmetricSecurityKey(signingKey), 
    SecurityAlgorithms.HmacSha256Signature);
encryptingCredentials = new EncryptingCredentials(new SymmetricSecurityKey(encryptKey), 
    SecurityAlgorithms.Aes256KW, SecurityAlgorithms.Aes256CbcHmacSha512);
```
* sign and encrypt
```
var tokenDescriptor = new SecurityTokenDescriptor
{
    Subject = new ClaimsIdentity(claims),
    Expires = DateTime.UtcNow.AddHours(4),
    SigningCredentials = signingCredentials,
    EncryptingCredentials = encryptingCredentials,
};
var token = tokenHandler.CreateToken(tokenDescriptor);
var jwtToken = tokenHandler.WriteToken(token);
```
* decrypt and verify signature
```
validationParm = new TokenValidationParameters
{
    ValidateIssuerSigningKey = true,
    IssuerSigningKey = new SymmetricSecurityKey(signingKey),
    TokenDecryptionKey = new SymmetricSecurityKey(encryptKey),
    ValidateIssuer = false,
    ValidateAudience = false,
    ValidateLifetime = true,
    RequireExpirationTime = false,
    ClockSkew = TimeSpan.Zero
};
tokenHandler.ValidateToken(token, validationParm, out SecurityToken validatedToken);
jwtToken = (JwtSecurityToken)validatedToken;
```
* in program.cs, add to DI
```
builder.Services.AddSingleton<IJWTUtil, JWTUtil>();
```
* In Service layer, get all user's claim from DB. This template just hardcode for demo
* Other user's profile data can be stored in ClaimsTypes.UserData
* Because it is JSON Web Encryption (JWE), user profile data is encrypted and being protected
```
public List<Claim> GetUserClaims(string userId)
{
    return new List<Claim> {
        new Claim(ClaimTypes.Name, userId),
        new Claim(ClaimTypes.Role, "AA01"),
        new Claim(ClaimTypes.Role, "AB01"),
        new Claim(ClaimTypes.Role, "AC01"),
        new Claim(ClaimTypes.UserData, "{StaffId=41776"),
        new Claim(ClaimTypes.UserData, "{Section=DIA"),
        new Claim(ClaimTypes.UserData, "{DateJoin=20220406")
    };
}
```
* Define a Login API Controller
* In client (illustrate below), all Login first before calling other APIs
* NTLM/Negotiate is required first. Login is just to obtain the access rights
* Hence, no [Authorize] attributes, all authenticated users are allowed to login. The return is the JWE refresh token, if newly generated. 
* The jwt cookie is in the http, use it to call other APIs
* First, validate the token, if still valid, extract the claims and user profile data for use, then return the original JWE
* If expired, retrieve up-to-date user claims from DB and generate a new JWE
* Refresh only when expired (default is 4 hours). Won't slow down due to frequent DB access
```
[ApiController]
[Route("Login")]
public class LoginController : ControllerBase
{
...
    [HttpGet(Name = "Login")]
    public async Task<IActionResult> Get(bool force) //provision to force regenerate jwt token
    {
        ...
        if (HttpContext.User.Identity.Name == "" || HttpContext.User.Identity.Name == null) {
            throw new InvalidUserException(); // Negotiate authentication is mandatory
        }

        if (!force && jwtUtil.ValidateToken(HttpContext.Request, out jwtToken, out token)) {
            refreshTokenDTO.TokenExpiry = jwtToken.ValidTo;
            refreshTokenDTO.Message = "Not Yet Expired";
            ...
        } else {
            List<Claim>? claims = _service.GetUserClaims(HttpContext.User.Identity.Name);

            ClaimsIdentity claimsIdentity = (ClaimsIdentity)HttpContext.User.Identity;
            Array.ForEach(claims.Where(c => c.Type == ClaimTypes.Role).ToArray(),
                c => claimsIdentity.AddClaim(c));
            authResult = jwtUtil.GenerateJwtToken(HttpContext.User.Identity.Name, claims);
            HttpContext.Response.Cookies.Append("X-UserRoles", authResult.Token!, 
                new CookieOptions() { HttpOnly = true });
            refreshTokenDTO.sRefreshToken = authResult.RefreshToken;
            refreshTokenDTO.Message = "New Token generated";
        }
    }
}
```
## Define Policy-based Authentication
* defines Requirements, which are the 'MODEL'. E.g. 'AA01', 'AB01'
* defines Policies that what Requirements are required. e.g. 'AA01' for API-1, 'AB01' for API-2
* defines Handlers for Policies to implement allow or reject access logics.
### setup required components
* define AccessCodeRequirement having parameter 'Role'
* AccessCodeRequirement("AA01") for Requirement 'AA01'
```
internal class AccessCodeRequirement : IAuthorizationRequirement
{
    public string Role { get; private set; }

    public AccessCodeRequirement(string role) { Role = role; }
}
```
* In Controller/API, we specify the Policy of Access
```
[HttpGet(Name = "GetUserList")]
[AccessCodeAuthorize("AA01")]
public async Task<IActionResult> Get([FromQuery] GetUserRequest request)
{
    var users = await _service.SearchAsync(request);
    return Ok(users);
}
```
* AccessCodeAuthorize will call the AccessCodeAuthorizeAttribute to determine the Policy for "AA01"
```
const string POLICY_PREFIX = "Role";
public AccessCodeAuthorizeAttribute(string role) => Role = role;

public string Role
{
    get
    {
        string role = Policy.Substring(POLICY_PREFIX.Length);
        if (role != "")
        {
            return role;
        }
        return "";
    }
    set
    {
        Policy = $"{POLICY_PREFIX}{value.ToString()}";
    }
}
```
* for setter of "AA01", it will make up a Policy called 'RoleAA01'
* for getter of 'RoleAA01', it will return "AA01"
* Then the AccessCodePolicyProvider will on-demand create the Policy for the API
```
internal class AccessCodePolicyProvider : IAuthorizationPolicyProvider
{
    const string POLICY_PREFIX = "Role";
...
    public Task<AuthorizationPolicy> GetPolicyAsync(string policyName)
    {
        if (policyName.StartsWith(POLICY_PREFIX, StringComparison.OrdinalIgnoreCase))
        {
            var policy = new AuthorizationPolicyBuilder();
            policy.AddRequirements(new AccessCodeRequirement(policyName.Substring(POLICY_PREFIX.Length)));
            policy.RequireAuthenticatedUser();
            return Task.FromResult(policy.Build());
        }
        return FallbackPolicyProvider.GetPolicyAsync(policyName);
    }
}
```
* <b>Note the "policy.RequireAuthenticatedUser()" configuration is very important, otherwise, NTLM/Negotiate won't happened.</b>
### Define the AccessCodeAuthorizationHandler for the Policies.
* Note that the context.Resource == HttpContext
* If the jwt token in Http cookie is valid and token's Name cliam == login User Id, add jwt's claims to User's Identity
* Then, check User's claims contains Policy Requirement's Role
* Note that even if HttpContext's jwt is invalid or missing, checking with original User's Identity Claim will continue. This is because with SpecFlow, Claims are directly inject into User's Identity and won't rely on jwt
* Optionally, we can hardcode access right "**99" that can access everything (commented in code below)
```
protected override Task HandleRequirementAsync(AuthorizationHandlerContext context, 
    AccessCodeRequirement requirement)
{
    string token;
    JwtSecurityToken jwtToken;

    HttpContext httpconcontext = (HttpContext)context.Resource;
    if (jwtUtil.ValidateToken(httpconcontext.Request, out jwtToken, out token) )
    {
        // Avoid hacker using other user's claims. Check the login user against the name in the JWT token
        if (context.User.Identity.Name ==
            jwtToken.Claims.Where(c => c.Type == ClaimTypes.Name).Select(c => c.Value).SingleOrDefault())
        {
            Array.ForEach(jwtToken.Claims.Where(c => c.Type == ClaimTypes.Role)
                .ToArray(), c => ((ClaimsIdentity)context.User.Identity).AddClaim(c));
        }
    }

    ClaimsPrincipal? userIdentity = context.User;
    if (userIdentity == null) return Task.CompletedTask; //Unauthorized anonymous user

    IEnumerable<Claim>? userClaims = userIdentity.Claims.Where(c => c.Type == ClaimTypes.Role);

    foreach (Claim claim in userClaims)
    {
        accessCodes += claim.Value + "/";
    }

    if (accessCodes.Contains(requirement.Role))
    {
        context.Succeed(requirement);
    }

    return Task.CompletedTask;
}
```
### Handle Authorization Error
* Define AuthorizationResultTransform to intercept Http 403 - forbidden and log details to Windows' eventlog
* Return User with message "Access denied. Please call IT Service Desk."
```
public async Task HandleAsync(
    RequestDelegate requestDelegate,
    HttpContext httpContext,
    AuthorizationPolicy authorizationPolicy,
    PolicyAuthorizationResult policyAuthorizationResult)
{
    if (policyAuthorizationResult.Forbidden && policyAuthorizationResult.AuthorizationFailure != null)
    {
        if (policyAuthorizationResult.AuthorizationFailure.FailedRequirements.Any(requirement => requirement is AccessCodeRequirement))
        {
            AccessCodeRequirement req = (AccessCodeRequirement)authorizationPolicy.Requirements
                .Where(requirement => requirement is AccessCodeRequirement).FirstOrDefault();

            string _message = String.Format(@"User Id ""{0}"" ""{1}"" to resource ""{2}"" denied, missing access code ""{3}""", 
            httpContext.User.Identity.Name,
            httpContext.Request.Method,
            httpContext.Request.Host + httpContext.Request.PathBase + httpContext.Request.Path, req.Role);
            _logger.LogError(9998, _message);

            httpContext.Response.StatusCode = (int)HttpStatusCode.Forbidden;
            await httpContext.Response.WriteAsync(JsonSerializer.Serialize(new { message = "Access denied. Please call IT Service Desk." }));
            return;
        }
    }
    await _handler.HandleAsync(requestDelegate, httpContext, authorizationPolicy, policyAuthorizationResult);
}
```
## Blazor Client
* HttpClient is injected in program.cs
```
builder.Services.AddScoped(sp => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });
```
* Define a RefreshToken function in Util class
* It calls the Login API. If jwt token cookie is valid, continue to use it to call other APIs
* otherwise, a refreshed token will be generated with up-to-date user claims in DB
* Use the new jwt cookie to call the desired API
```
namespace Client {
    public class HttpUtil {
        private readonly HttpClient _http;
        private IJSRuntime _jSRuntime;
        public HttpUtil(HttpClient http, IJSRuntime jsRuntime) {
            _http = http;
            _jSRuntime = jsRuntime;
        }
        public async Task<HttpResponseMessage> PostAsync(string? requestUri, HttpContent? content) {
            await RefreshToken();
            return await _http.PostAsync($"{requestUri}", content);           
        }
        private async Task RefreshToken() {
            var refreshToken = await _http.GetFromJsonAsync<RefreshTokenResponse>("Login?force=false") ?? null;
            ...
        }
```
* Inject this Util class in program.cs
```
builder.Services.AddScoped<HttpUtil>();
```
## Client razor files
* in razor, just use the HttpUtil to call API
```
@inject HttpUtil _httpUtil

@code {
...
    async Task Send()
    {
...
var response = await _httpUtil.GetAsync("users/GetPayslip?userId=" + user.Id);
```
## How to test API using Swagger UI
* Call login first to obtain the jwt cookie
* Then, call other APIs
* Please also refer to Antiforgery wiki

## References:
* Simple Role Provider https://gist.github.com/DamienBraillard/4dbd6aa2c56edf5a8e57c59b6e08da94
* Add header to Swagger https://www.thecodebuzz.com/add-custom-header-parameter-net-core-api-swagger/
* JWT Token Authentication And Authorizations https://www.c-sharpcorner.com/article/jwt-token-authentication-and-authorizations-in-net-core-6-0-web-api/
* API JWT Authentication https://dev.to/moe23/asp-net-core-5-rest-api-authentication-with-jwt-step-by-step-140d 
* Retrieve JWT user data https://stackoverflow.com/questions/67310543/how-use-a-jwt-token-to-retrieve-current-user-data-in-net-core-api
* JWT Authentication example https://jasonwatmore.com/post/2021/12/14/net-6-jwt-authentication-tutorial-with-example-api
* Custom Authorization Policy https://docs.microsoft.com/en-us/aspnet/core/security/authorization/iauthorizationpolicyprovider?view=aspnetcore-6.0
* AspNetCore Doc https://github.com/dotnet/AspNetCore.Docs
* Authorize with a specific scheme https://docs.microsoft.com/en-us/aspnet/core/security/authorization/limitingidentitybyscheme?view=aspnetcore-6.0

