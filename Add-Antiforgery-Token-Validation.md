# Add Antiforgery Token Validation
## How it works for API
* Upon login, populate user's Identity, including Claims
* Generate a random Antiforgery Token embedding user's Identity
* In Response, create a Cookie for the Token
* Client read the Token in cookie and create a Token header
* aspnet Core match the header against the cookie, including user's Identity
## API Program.cs
* Mandate all Controllers to validate Antiforgery Token
```
builder.Services.AddMvc(options =>
{
    options.Filters.Add<ValidateAntiForgeryTokenAttribute>();
});

```
* Add annotation to Controller (to avoid code scanner issues)
```
[HttpPost(Name = "AddNewUser")]
[AccessCodeAuthorize("AB01")]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Add([FromBody] AddUserRequest request) {...}
```
* Define name of the Token Header
```
builder.Services.AddAntiforgery(options => {
    options.HeaderName = "X-CSRF-TOKEN-HEADER";
});
```
## in Controllers (Add/Update/Delete)
* Specify ValidateAntiForgeryToken to avoid Coverity Error 
```
[HttpPost(Name = "AddNewUser")]
[AccessCodeAuthorize("AB01")]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Add([FromBody] AddUserRequest request) {}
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
* Call Login first, read the Token Cookie and add a Token in the Request Header
* Note the JSRuntime interop calling the JavaScript function above
* Then use the XSRF-TOKEN header to call the desired API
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
            AuthResult authResult;
            authResult = await _http.GetFromJsonAsync<AuthResult>("Login");

            _http.DefaultRequestHeaders.Remove("X-UserRoles");
            _http.DefaultRequestHeaders.Add("X-UserRoles", authResult.Token);

            var token = await _jSRuntime.InvokeAsync<string>("getCookie", "XSRF-TOKEN");
            _http.DefaultRequestHeaders.Remove("X-CSRF-TOKEN-HEADER");
            _http.DefaultRequestHeaders.Add("X-CSRF-TOKEN-HEADER", token);
        }
```
## Client Program.cs
```
builder.Services.AddScoped<HttpUtil>();
```
## Client razor files
* RefreshToken already added the Antiforgery Token in the Request Header for the next API call
```
@inject HttpUtil _httpUtil

@code {
...
    async Task Send()
    {
...
var response = await _httpUtil.GetAsync("users/GetPayslip?userId=" + user.Id);
```