# Add Antiforgery Token Validation
## How it works for API
* Upon login, populate user's Identity, including Claims
* Generate a random Antiforgery Token embedding user's Identity
* In Response, create a Cookie for the Token
* Client read the Token in cookie and create a Token header
* aspnet Core match the header against the cookie, including user's Identity
## Program.cs
* Mandate all Controllers to validate Antiforgery Token
* Skip Antiforgery validation for Specflow
```
if (builder.Environment.IsEnvironment("SpecFlow"))
{
...
} else {
...
    builder.Services.AddMvc(options =>
    {
        options.Filters.Add<ValidateAntiForgeryTokenAttribute>();
    });
}
```
* Define name of the Token Header
```
builder.Services.AddAntiforgery(options => {
    options.HeaderName = "X-CSRF-TOKEN-HEADER";
});
```
## LoginController
* Populate user's Identity & Claims from user's profile retrieved from DB
* Generate a random Antiforgery Token embedding user's Identity
* Add a Token cookie to the Response
* Ignore Antiforgery Token Validation for Login. Do the same to other Controllers, such as ErrorController
```
[Route("Login")]
[ApiController]
[IgnoreAntiforgeryToken]
public class LoginController : ControllerBase
...
    [HttpGet(Name = "Login")]
    public async Task<IActionResult> Get()
    {
        ...
        ClaimsIdentity claimsIdentity = (ClaimsIdentity)HttpContext.User.Identity;
        Array.ForEach(claims.Where(c => c.Type == ClaimTypes.Role).ToArray(),
            c => claimsIdentity.AddClaim(c));

        AntiforgeryTokenSet? tokens = antiforgery.GetAndStoreTokens(HttpContext);
        HttpContext.Response.Cookies.Append("XSRF-TOKEN", tokens.RequestToken, new CookieOptions() { HttpOnly = false });

```
## Client (index.html)
* Define the "getCookie" JavaScript function
```
<html lang="en">
<body>
...
    <script>
        function getCookie(cname) {
            var decodedCookie = decodeURIComponent(document.cookie);
            var ca = decodedCookie.split(';');
            for (var i = 0; i < ca.length; i++) {
                var arr = ca[i].split('=');
                if (arr[0] == cname)
                    return arr[1]
            }
            return "";
        }
    </script>
</body>
</html>
```
## Client (Util.cs)
* After calling Login, read the Token Cookie and add a Token in the Request Header
* Note the JSRuntime interop calling the JavaScript function above
```
public async Task RefreshToken()
{
...
    authResult = await Http.GetFromJsonAsync<AuthResult>("Login");
...
    var token = await _jSRuntime.InvokeAsync<string>("getCookie", "XSRF-TOKEN");
    Http.DefaultRequestHeaders.Remove("X-CSRF-TOKEN-HEADER");
    Http.DefaultRequestHeaders.Add("X-CSRF-TOKEN-HEADER", token);
}
```
## Client
* RefreshToken already added the Antiforgery Token in the Request Header for the next API call
```
@code {
...
    async Task Send()
    {
...
        await utility.RefreshToken();
        var response = await Http.GetAsync("users?Search=" + _getUser.Search);
```