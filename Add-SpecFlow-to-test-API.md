# Add SpecFlow to test API
## How the connection string is passed to EF
### Connection string defined in appsettings (different environments)
```
"ConnectionStrings": {
"DDDConnectionString": "Server=(localdb)\\ProjectsV13;Database=DDDSample;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```
### Program.cs: Pass connection string to autofac for registration
```
builder.Host.ConfigureContainer<ContainerBuilder>(cbuilder 
    => cbuilder.RegisterModule(new API.RegisterModule(builder.Configuration.GetConnectionString("DDDConnectionString"))));

```
### autofac registration using the connection string passed in
```
public class RegisterModule : Module
{
    public string _dbconstr { get; }

    public RegisterModule(string dbconstr) {
        this._dbconstr = dbconstr;
    }
    protected override void Load(ContainerBuilder builder) {
        builder.Register(c => {
            var options = new DbContextOptionsBuilder<EFContext>();
            options.UseLoggerFactory(c.Resolve<ILoggerFactory>()).EnableSensitiveDataLogging();
            options.UseSqlServer(_dbconstr, b => b.MigrationsAssembly("P3.Data"));
            return options.Options;
        }).InstancePerLifetimeScope();

```
## Define a different connection string for SpecFlow to run API
### in appsetting.test.json
```
"ConnectionStrings": {
"DDDConnectionString": "Server=(localdb)\\ProjectsV13;Database=DDDSample1;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```
### Progarm.cs
* Since the class name 'Program' is missing in .NET6 minimal API, we need to artifically add one for Specflow to resolve the WebApplicationFactory<Program>
```
// Define class name 'Program' for Specflow to work
public partial class Program { }
```
* Since SpecFlow WebApplicationFactory doesn't support NTLM/Negotiate, use a seperate "SpecFlow" environment.
```
if (builder.Environment.IsEnvironment("SpecFlow"))
{
    builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer();
} else {
    builder.Services.AddAuthentication(NegotiateDefaults.AuthenticationScheme)
    .AddNegotiate();
}
```
### Create a MyWebApplicationFactory from WebApplicationFactory
* override the IHost to append a InMemoryCollection with new connection string
* this InMemoryCollection will take precedence when the API program.cs execute
```
IConfigurationRoot config;
public MyWebApplicationFactory(IConfigurationRoot config) : base()
{
    this.config = config;
}
protected override IHost CreateHost(IHostBuilder builder)
{
    builder.ConfigureHostConfiguration(config =>
    {
        config.AddInMemoryCollection(new Dictionary<string, string> { 
            { "ConnectionStrings:DDDConnectionString", this.config.GetConnectionString("DDDConnectionString") }
        });
    });
    return base.CreateHost(builder);
}
```
### In StepDefinitionBase, create MyWebApplicationFactory to host API using new connection string
* note the use of 'Program' to create the API.
```
public StepDefinitionBase(ScenarioContext context)
{
    // Inject auto test connection string to application under test
    projectDir = Directory.GetCurrentDirectory();
    configPath = Path.Combine(projectDir, "appsettings.test.json");
    config = new ConfigurationBuilder().AddJsonFile(configPath).Build();

    this.context = context;
    this.webApplicationFactory = new MyWebApplicationFactory<Program>(config);
```
* define a function to set http header authentication value
```
public void SetAuthorization(string auth)
{
    client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue(auth);
}
```
* define a TestAuthHandler class to inject http authorization headers
```
public class TestAuthHandler : AuthenticationHandler<TestAuthHandlerOptions>
{
...
    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
...
            claims = new List<Claim> { new Claim(ClaimTypes.Name, userId) };
...
            claims = new List<Claim> { new Claim(ClaimTypes.Name, "Test user") };
...
            claims.Add(new Claim(ClaimTypes.NameIdentifier, auth[0]));
...
            claims.Add(new Claim(ClaimTypes.NameIdentifier, _defaultUserId));

        // TODO: Add as many claims as you need here
        claims.Add(new Claim(ClaimTypes.Role, "AA01"));
        claims.Add(new Claim(ClaimTypes.Role, "AB01"));
        claims.Add(new Claim(ClaimTypes.Role, "AC01"));

        var identity = new ClaimsIdentity(claims, AuthenticationScheme);
        var principal = new ClaimsPrincipal(identity);
        var ticket = new AuthenticationTicket(principal, AuthenticationScheme);

        var result = AuthenticateResult.Success(ticket);

        return Task.FromResult(result);
    }
}
```
* Although we directly inject authorization and skip jwt token authorization, we still need to define a secret jwt signing key to avoid null reference.
* in appsettings.specflow.json
```
  "JwtConfig": {
    "Secret": "ijurkbdlhmklqacwqzdxmkkhvqowlyqa"
  } //https://www.browserling.com/tools/random-string

```
## Define a common 'Given InitDB'
### Create a EF context with new connection string
```
[Given(@"InitDB")]
public void GivenInitDB()
{
    // prepare an empty database for auto test
    using var provider = new ServiceCollection()
        .AddDbContext<Data.EF.EFContext>(options =>
                options.UseSqlServer(config.GetConnectionString("DDDConnectionString")))
        .AddScoped<Data.EF.EFContext>()
        .BuildServiceProvider();
```
### Drop all tables if exist and call DB migration to create a blank DB
```
using (var scope = provider.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<Data.EF.EFContext>();
    
    db.Database.ExecuteSqlRaw("Drop Table IF Exists Payslips");
    db.Database.ExecuteSqlRaw("Drop Table IF Exists Users");
    db.Database.ExecuteSqlRaw("Drop Table IF Exists Departments");
    db.Database.ExecuteSqlRaw("Drop Table IF Exists __EFMigrationsHistory");
    db.Database.Migrate();

```
### Create neccessary basic entities e.g. code tables
```
using (var scope = provider.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<Data.EF.EFContext>();

    DbSet<Department> _dbSet = db.Set<Department>();
    _dbSet.Add(new Department("IT", "Information Technology"));
    db.SaveChanges();
```
### Add required JWT components
* in appsettings.specflow.json, add secret jwt signing key to avoid null reference.
```
  "JwtConfig": {
    "Secret": "ijurkbdlhmklqacwqzdxmkkhvqowlyqa"
  } //https://www.browserling.com/tools/random-string

```
* 